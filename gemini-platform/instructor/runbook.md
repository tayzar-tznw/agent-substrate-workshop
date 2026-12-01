# インストラクター進行手順書（ランブック）

**検証済みターゲット:** `SUBSTRATE_REF=v1.0.0`（`SUBSTRATE_IMAGE_REPO=ghcr.io/agent-substrate/substrate`、`SUBSTRATE_IMAGE_TAG=${SUBSTRATE_REF}`）。GKE `1.37` Rapid（BYO の `2× c3-standard-4` およびクラスルームサイジングの `2× n1-standard-4` Intel Skylake）上で `gemini-3.8-flash`（`MOCK_LLM=false`、`MODEL_LOCATION=global`）を使用し、モジュール `00` から `07` までエンドツーエンドで実機検証済みです。

**実測ライブベンチマーク（公開イメージ使用時）:**
- **コールドなモジュール 00 セットアップ（`make gcp` + `make install-bg` + `make prod-sim` + `make verify MODULE=0`）**: エンドツーエンドで **`2m 45s`**。
- **インクリメンタル `ko` エージェントビルド（`alpine/git:latest` 上での `make build-agent`）**: **5 秒未満**。
- **`ActorTemplate` ゴールデンスナップショット作成（`sre-agent-v1..v4`）**: **`15–25s`**。
- **サスペンド中の Incident Actor のウェイクレイテンシ（Cloud Storage `SNAPSHOT_FIDELITY_MEMORY` からの `atenet-router` 経由の `ResumeDurationMs`）**: **100 ms 未満**（クラスルーム SLO: 400 ms 未満）。

## 1週間前

1. **スクラッチの Google Cloud プロジェクトで `SUBSTRATE_REF` をエンドツーエンドで検証する。**
   - **公開イメージモード（`workshop.env.example` のデフォルト）**: `SUBSTRATE_IMAGE_REPO=ghcr.io/agent-substrate/substrate` および `SUBSTRATE_IMAGE_TAG=${SUBSTRATE_REF}` により、ローカルでの Docker ビルドなしに `ate-system` をデプロイし `ateworker-gvisor` を固定できるため、Cloud Shell のホームディレクトリ使用量を `5 GB` 上限内に十分に収められます。
   - **ソースビルドモード**: ローカルの Docker `buildx` デーモンを使ってアップストリームの Substrate コミットをテストする場合のみ、`workshop.env` の `SUBSTRATE_IMAGE_REPO` と `SUBSTRATE_IMAGE_TAG` を空にしてください。
   - `bin/` を `PATH` に追加した状態で、フルクラスタコントラクトテストスイートを実行します:
     ```bash
     export PATH="$PWD/bin:$PATH"
     make e2e
     ```
2. **決定論的フォールバックパス（`MOCK_LLM=true`）を確認する。**
   - 会場の Wi-Fi やリージョナルモデルクォータが劣化した状態でも、ワークショップがエンドツーエンドでパスすることを確認します:
     ```bash
     MOCK_LLM=true make e2e
     MOCK_LLM=false make gateway
     ```
3. **Agent Substrate とは独立して変動する外部ピン留めバージョンを確認する。**
   - **Gemini platform** 上の `MODEL_LOCATION=global` で `GEMINI_MODEL=gemini-3.8-flash` が有効であることを確認します。
   - 現在の Cloud Shell の Go バージョンで `github.com/google/ko@v0.19.1` が問題なくビルドできることを確認します。
   - `gcloud` でコンテキストアウェアなクライアント証明書が有効になっている Linux ワークステーションでは、バックグラウンドのテレメトリサブプロセスが `~/.config/gcloud/caa_cert.pem` で競合しないよう、`export CLOUDSDK_CORE_DISABLE_USAGE_REPORTING=true` を設定してください（`scripts/lib.sh` 内ではすでにエクスポートされています）。
4. **受講者用プロジェクトと GKE `1.37+` クラスタをプロビジョニングする。**
   - **Bring-your-own / スクラッチプロジェクト（`2× c3-standard-4`）**:
     ```bash
     gcloud beta container clusters create "$CLUSTER_NAME" \
       --project "$PROJECT_ID" \
       --location us-central1-a \
       --release-channel rapid \
       --cluster-version 1.37 \
       --machine-type c3-standard-4 \
       --num-nodes 2 \
       --gateway-api=standard \
       --workload-pool "$PROJECT_ID.svc.id.goog" \
       --enable-managed-prometheus \
       --managed-otel-scope=COLLECTION_AND_INSTRUMENTATION_COMPONENTS

     gcloud container clusters update "$CLUSTER_NAME" \
       --project "$PROJECT_ID" \
       --location us-central1-a \
       --add-maintenance-exclusion-name workshop-freeze \
       --add-maintenance-exclusion-start "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
       --add-maintenance-exclusion-end "$(date -u -d '+2 days' +%Y-%m-%dT%H:%M:%SZ 2>/dev/null || date -u -v+2d +%Y-%m-%dT%H:%M:%SZ)" \
       --add-maintenance-exclusion-scope no_minor_or_node_upgrades
     ```
   - **Google Skills（Qwiklabs）クラスルーム（`gcp_medium_extra`）**:
     - **リソース予算**: `gcp_medium_extra`（`duration: 90`、`max_duration: 180`）では、受講者プロジェクトごとに `8 vCPU` および `700 GB` Persistent Disk SSD の上限が強制されます。ゾーン GKE `1.37` Rapid クラスタ（`ate-cluster`）を **`2× n1-standard-4`** ノード（`--min-cpu-platform="Intel Skylake"` にピン留め）でプロビジョニングし、`make preflight` の均一 CPU チェックがパスしてワーカー間での `SNAPSHOT_FIDELITY_MEMORY` 復元が成功するようにしてください。
     - **オートスケールなしでの Pod 収容**: ワークショップ全体の Pod リクエスト（`WorkerPool` `2× 250m / 1Gi`、`sre-gateway` `100m / 128Mi`、`ledger-api` `50m / 64Mi`、`ops-hub` `50m / 64Mi` = 計 `700m` CPU / `2.25Gi` RAM）は、`ENABLE_COMPUTE_CLASS_AUTOPROVISION=false` の状態で 2 台の `n1-standard-4` ノード上にスケジュールされ、Substrate にバンドルされた `500 GiB` の Postgres PVC も `700 GB` SSD クォータ内に収まります。
     - **HotLab 事前ウォームアップ（`max_hot_labs`）**: `gcp_medium_extra` はシステム全体の HotLab（`PrivilegedProjectVariantPolicy`）を禁止しています。信頼できるクラスルーム（対面イベント、または受講者フィルターに `*` ワイルドカードを含まないドメイン制限付きバーチャルクラスルーム）上で **クラスルーム単位の HotLab**（`max_hot_labs: 150` または参加人数 + 20%）を設定してください。任意でラボの Terraform スタートアップスクリプト内で `make gcp && make install && make prod-sim` を実行し、受講者が `ate-system` と `prod-sim` がすでにウォーム状態になった状態から開始できるようにします。

## 当日

- 受講者が一時的なクォータ遅延に遭遇した場合に `/`, `/sessions`, `/catalog`, `/about` をライブでデモできるよう、完了状態まで進めた専用のインストラクター用クラスタ（`make catch-up MODULE=7` および `make forward-gateway`）を用意しておきます。
- 開場前に会場のカンファレンス Wi-Fi 経由で `make forward-gateway`（`localhost:8081`）または Cloud Shell の **Web Preview（ポート 8081）** をテストします。
- ブラウザのタブで [`instructor/troubleshooting.md`](troubleshooting.md) を開いておきます。

## 95 分標準タイムラインとトークトラック

| モジュール | 分 | コア教育ポイント | 遅れた場合の短縮策 |
|---|---|---|---|
| 0 セットアップ | 15 | 均一 CPU メモリ復元要件、クォータセーフな `ComputeClass`、非同期ランタイムブートストラップ（既存クラスタでのコールドインストールは `2m 45s`、新規クラスタ作成込みで約 15 分）。 | ローカルの `forward-ops-hub` / `forward-ledger` curl をスキップし、`make verify MODULE=0` へ直接進みます。 |
| 1 Actor 境界 | 12 | gVisor 内のステートフルな `/workspace` git ツール vs 環境認証情報ゼロ。`sre-gateway` が ID を保持します。 | `modules/01-actor-boundary/solution/main.go` から `WORKSHOP(module-1)` を貼り付けます。 |
| 2 Sessions & Memory | 15 | 生の GCS スナップショット（`1` Actor、`1` テンプレート） vs `0 vCPU` の **Gemini Sessions** 台帳 vs Actor 間共有の **Gemini Memory Bank**。 | 画面上で `INC-403` の兄弟インシデント想起をデモし、`make verify MODULE=2` へ進みます。 |
| 3 Skill Registry | 12 | `SKILL.md` をイメージに焼き込むとゴールデンスナップショットが頻繁に更新されます。`SkillToolset` は SHA-256 付きの `v1 -> v2` アーカイブをライブで取得します。 | 手動で `SKILL.md` を編集する代わりに、`v1` と `v2` の差分を一緒に確認します。 |
| 4 Agent Registry、MCP & A2A | 14 | GKE Agent Card 検出、ガバナンス付き MCP ツールセット、`toolconfirmation` による `0 vCPU` でのパーキング（100 ms 未満でウェイク）。 | ステップ 6（`POST /a2a` ピア呼び出し）をインストラクター端末からデモします。 |
| 5 ゼロトラストガバナンス | 14 | エージェントの再ビルドゼロ: `GCPAgentGateway` + `GCPAuthzPolicy`、Pod **Agent Identity**、`INC-409` での **Model Armor** `403`、3LO PKCE、トークン `0` 件のスナップショット。 | ブラウザのポップアップブロッカーで OAuth 同意が遅れる場合は、ヘッドレスの `complete_3lo_pkce_grant` を使用します。 |
| 6 オブザーバビリティ & 評価 | 10 | `ActorTemplate` スコープの Prometheus メトリクス vs スクラブ済み W3C `gen_ai.*` トレース + Pure Go の `make eval` + SCC 異常検出。 | Cloud Monitoring チャートの反映を待つ代わりに、**Incident Console** の **Trace & online evals** ウォーターフォールを確認します。 |
| 7 まとめ | 3 | **Actor Boundary** の内側 vs 外側のまとめ、オプションの Ambient + SWP イグレスオーバーレイ、および後片付け。 | セルフペースの読者向けに付録の `ambient-swp-egress-overlay.yaml.tmpl` を案内します。 |

受講者が 2 モジュール以上遅れた場合は、`make catch-up MODULE=N`（不完全な `sre-agent-v*` テンプレートをビルドしてしまった場合は `RESET=1` を追加）を実行してもらい、モジュール `N` の開始状態にクリーンに着地させます。

## 60-minute 短縮セッションのカットライン

60 分のカンファレンスブレークアウト枠でこのワークショップを実施する場合:

1. **モジュール 00 の事前ウォームアップ（会場内 `0 分`）**: クラスルームのプロビジョニング中に `make catch-up MODULE=1` を実行し、受講者が Cloud Shell を開いた時点で `ate-system`、`prod-sim`、`ComputeClass/substrate-gvisor`、およびリージョナル `Gateway` がすでに稼働している状態にします。
2. **モジュール 01–02 ハンズオン（`25 分`）**: 受講者は `WorkerPool/sre-workers` と `sre-gateway` をデプロイし、`WORKSHOP(module-1)` と `WORKSHOP(module-2)` を完了して、`/sessions` で `0 vCPU` の `inc-402` を確認し、`INC-403` のメモリ想起をテストします。
3. **モジュール 03 ライブデモ + `catch-up MODULE=5`（`10 分`）**: インストラクター画面で `make publish-skill REV=v1` -> `REV=v2` のホットリロード（`SNAP_BEFORE == SNAP_AFTER`）をデモし、その後受講者に `make catch-up MODULE=5` を実行してもらって `sre-agent-v4` をステージングします。
4. **モジュール 04 Remediation Gate（`10 分`）**: 受講者は `INC-402` の修復をトリガーし、`adk_request_confirmation` で `inc-402` が `0 vCPU` へサスペンドすることを確認し、**Incident Console** で **Approve remediation** をクリックして 100 ms 未満のウェイクと `ledger-api` の復旧を確認します。
5. **モジュール 05–06 ガバナンス & 評価（`15 分`）**: どちらのモジュールも `cmd/agent` の再ビルドは不要です。受講者は `make governance` を実行し、`INC-409` での **Model Armor** `403` ブロックを発生させ、3LO 認可を完了し、`make audit-snapshot`（トークン一致 `0` 件）および `make eval`（全 4 つのルーブリックで `>= 0.80`）を実行します。

## イベント終了後

- **クラスタを維持し、ワークショップ状態のみをリセット**: `make teardown YES=1` を実行すると、`ate-system` を保持したまま `ATESPACE`（`workshop-301`）、Namespace `workshop-301` および `prod-sim`、`ComputeClass/substrate-gvisor`、`PodMonitoring/sre-gateway`、および Cloud Storage の Actor スナップショットを削除します。
- **フルリソースクリーンアップ**: `make teardown ALL=1 YES=1` を実行すると、さらにスナップショットバケット、Artifact Registry リポジトリ、`ReasoningEngine` ランタイム、**Model Armor** テンプレート、**AuthProvider**、**Skill Registry** バンドル、プロジェクト IAM バインディング、および `ate-snapshot-transfer` サービスアカウントを削除します。なお、その後 `make gcp && make install` を再実行するまで、`ate-system` はスナップショットの作成やワークショップイメージのプルができなくなります。
- **クラスタ削除**: `make delete-cluster YES=1` を実行すると、`ate-system/postgres` をスケールダウンし、基盤ディスクがクラスタより長く残らないようすべての PersistentVolumeClaim を削除したうえで、`CLUSTER_NAME` を削除します。
