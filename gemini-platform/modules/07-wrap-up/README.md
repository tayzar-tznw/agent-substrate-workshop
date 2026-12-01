# まとめと本番環境パターン (3 min)

これで、GKE 上の **Agent Substrate**（`v1.0.0`）内で稼働し、**Actor 境界（Actor Boundary）** を越えて **Gemini platform** と統合された、ステートフルな **ADK Go v2** **Platform SRE Triage Agent** の構築、アップグレード、ガバナンス、トレース、および評価が完了しました。

## アーキテクチャの総括: Actor 境界の内側 vs. 外側

| レイヤー | Actor 境界の内側（GKE 上の Agent Substrate） | Actor 境界の外側（Governed Broker & Gemini platform） |
|---|---|---|
| **コンピュートと状態** | 永続的な `/workspace` Git チェックアウトを備えた共有 **Golden Snapshot** から 400 ms 未満で起動するインシデント単位の `gVisor` **Incident Actor**（`inc-402`、`inc-403`）。アイドル時や人間の承認待ち時は Cloud Storage 上で **`0 vCPU` / `0 MB RAM`** にサスペンド。 | **Session Ledger**（**Gemini Sessions**）が Actor スリープ中にゼロウェイクで `ListEvents` を提供。**Consolidated Memory（統合メモリ）**（**Gemini Memory Bank**）が `v1 -> v4` ロールアウトや兄弟インシデントを越えて根本原因を蒸留。 |
| **機能とロールアウト** | `ADK Go v2` `SkillToolset` が検証済みアーカイブを `/workspace/.skills/` に展開。`toolconfirmation` が影響範囲の大きい修復をクリーンに一時停止。 | **Skill Registry** がコンテナの再ビルドゼロで SHA-256 検証済みの `SKILL.md` + POSIX スクリプト（`v1 -> v2`）を配信。**Agent Registry** が `/.well-known/agent-card.json`（**A2A**）とガバナンス対象 **MCP** サーバーを公開。 |
| **ID と認証情報** | **100% キーレスサンドボックス**: 環境変数、`/workspace`、Cloud Storage メモリスナップショットのいずれにも Workload Identity トークン、OAuth クライアントシークレット、ベアラートークンがゼロ（`make audit-snapshot`）。 | `sre-gateway` が **Pod Agent Identity** SPIFFE SVID + **Auth Manager** 3LO OAuth（`S256` PKCE）を短命（≤ 15m）のインメモリボールトに保持し、アウトバウンドホップでのみデュアル `operator + agent` 属性付きで認証情報を注入。 |
| **防御とオブザーバビリティ** | デフォルト拒否の `EgressPolicy` がサンドボックスのエグレスを `sre-gateway` のみに制限。ADK がキーレスの `/otlp/v1/traces` 経由で `invoke_agent` & `execute_tool` スパンを出力。 | `GCPAgentGateway` + `GCPAuthzPolicy` + **Model Armor** がプロンプトインジェクション（`INC-409`）をインラインでブロック。`sre-gateway` が **Cloud Trace** エクスポート前にシークレットを除去し、4 ルーブリックの Pure-Go **オンライン評価** を実行して **SCC 異常検出** に連携。 |

## オプションの本番環境パターン: GKE Ambient Networking + Secure Web Proxy (`AGENT_TO_ANYWHERE`)

`ATESPACE` の内側では、Agent Substrate の `atenet-egress` が L7 ホスト名 `EgressPolicy` を強制し、**Incident Actor** が `sre-gateway` とのみ通信できるようにします。`sre-gateway` 自体が外部 SaaS API（GitHub.com、PagerDuty、Slack など）に接続する本番環境では、プラットフォームチームはブローカー Namespace 上で **GKE Ambient Networking**（`GCPEgressPolicy` + `GCPBackend`）と **Secure Web Proxy**（`AGENT_TO_ANYWHERE`）を組み合わせ、サイドカーなしで `sre-gateway` からのすべての外部 TLS 接続が中央監査された L7 プロキシを通過するようにします。

[`manifests/ambient-swp-egress-overlay.yaml.tmpl`](manifests/ambient-swp-egress-overlay.yaml.tmpl) でレンダリングされた本番オーバーレイを確認します。

```bash
source scripts/env.sh
scripts/render.sh modules/07-wrap-up/manifests/ambient-swp-egress-overlay.yaml.tmpl
```

このマニフェストによって強制される 2 つの GKE `networking.gke.io/v1` スキーマルールに注目してください。
1. **`GCPBackend`（`sre-swp-egress-backend`）** は、単一の **Secure Web Proxy** ゲートウェイリソース URI（`projects/${PROJECT_ID}/locations/${REGION}/gateways/sre-swp-egress-gateway`）を含む `spec.serviceUris` **のみ** を指定します。
2. **`GCPEgressPolicy`（`name: default`、Namespace ごとにシングルトン）** は `GCPBackend/sre-swp-egress-backend` をターゲットとし、`excludeCIDRRanges`（`10.0.0.0/8`、`172.16.0.0/12`、`192.168.0.0/16`）を設定することで、クラスタ内の東西トラフィック（`atenet-router`、`ops-hub`、`ledger-api`）をクラスタネットワーク上で直接通信させたまま、インターネット向けエグレスのみを Secure Web Proxy URL リスト経由でルーティングします。

## コンピュート取得性（compute obtainability）とスナップショット忠実性のための本番チェックリスト

- **`WorkerPool` ごとの均一 CPU マイクロアーキテクチャ**: メモリスナップショット復元（`SNAPSHOT_FIDELITY_MEMORY`）には、サスペンドノードとレジュームノード間で一致するホスト CPU 命令セットが必要です。本番の `WorkerPool` Pod は、明示的な `nodePoolAutoCreation` ルールとアクティブなターンウィンドウより長く調整された `consolidationDelayMinutes` を持つ `ComputeClass`（`c3`、`n4`、または `n2`）に固定してください。
- **CI/CD におけるゼロトークンスナップショット不変条件**: ブローカールートや MCP ツールアノテーションを変更するたびに、リリースゲートとして `scripts/audit-snapshot.sh` と `bin/evalrunner --min-score 0.85` を実行してください。

## チェックポイント

環境をクリーンアップする前に、モジュール 07 のマニフェストとティアダウン準備状況を検証します。

```bash
make verify MODULE=7
```

## クリーンアップ

環境をプロビジョニングした方法に合わせてクリーンアップレベルを選択してください。

1. **GKE クラスタと `ate-system` を保持し、ワークショップのワークロード（`workshop-301`、`prod-sim`、`ComputeClass`、スナップショット）を削除する:**
   ```bash
   make teardown YES=1
   ```
2. **プロジェクトリソースの完全クリーンアップ（スナップショット GCS バケット、Artifact Registry リポジトリ、マネージドセッション/メモリランタイム、Model Armor テンプレート、AuthProvider、Skill Registry バンドル、および IAM バインディングも削除します）:**
   ```bash
   make teardown ALL=1 YES=1
   ```
3. **自身で作成した GKE クラスタをクリーンに削除する（最初に PersistentVolume を解放します）:**
   ```bash
   make delete-cluster YES=1
   ```
