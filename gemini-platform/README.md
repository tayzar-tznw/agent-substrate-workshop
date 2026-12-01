# GKE 上の Agent Substrate と Gemini platform によるエンタープライズ AI エージェント

Google Kubernetes Engine（GKE）上の **Agent Substrate（`v1.0.0`）** 内で **Incident Actor** として動作し、**Actor 境界**を越えて **Gemini platform** と統合された、ステートフルな **ADK Go v2**（`google.golang.org/adk/v2`）**プラットフォーム SRE トリアージエージェント**を構築、アップグレード、ガバナンス、評価します。

> [`GoogleCloudPlatform/agent-substrate-workshop`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop) のエンタープライズ AI エージェントワークショップです。

8 つのモジュールを通じた約 95 分間で、以下を実践します。

- 均一 CPU 構成の GKE `1.37+` 前提条件を検証し、クォータセーフな `ComputeClass`（`substrate-gvisor`）を適用し、Agent Substrate `v1.0.0` をインストールして、`prod-sim` 内に自己完結型の Git、Ticket、MCP、OAuth 2.0 **Operations Hub**（`ops-hub`）とともに劣化状態のライブマイクロサービス（`ledger-api`）を起動します。
- 厳格な `EgressPolicy` 越しに、**Gemini platform**（Model Garden）上の **Gemini** を介して **Google Cloud コンソール**風の **Incident Console** を提供する常時稼働の **Governed Broker**（`sre-gateway`）経由でルーティングされる、`gVisor` **Incident Actor**（`port 80`、`Golden Snapshot`、`/workspace` 永続ディレクトリ）内のキーレス **ADK Go v2** トリアージエージェントを配線します。
- ゼロウェイク（`0 vCPU`）検査のためにターンイベントを **Session Ledger**（**Gemini Sessions**）に永続化し、コンテナテンプレートのアップグレード（`v1` -> `v2`）後も存続して兄弟 Incident Actor 間で想起可能な **Consolidated Memory**（**Gemini Memory Bank**）を抽出します。
- コンテナの再ビルドやゴールデン・スナップショットの作り直しを一切行わずに、実行時に **Skill Registry** から SHA-256 検証済みの **Procedural Skills**（`v1` -> `v2`）をパッケージ化してプルします。
- **Agent Registry** に **A2A** Agent Card を登録してガバナンスされた **MCP** サーバーを検出し、ADK の Human-in-the-Loop **Remediation Gate**（`toolconfirmation`）で一時停止して Actor を Cloud Storage にサスペンド（`0 vCPU`）し、オペレーター承認後に 400 ミリ秒未満でウェイクして検証済みの Git 修正をプッシュします。
- モジュール 05 で多層防御のゼロトラストガバナンスを強制します: 宣言的な GKE **Agent Gateway**（`Gateway` + `GCPAgentGateway` + `GCPAuthzPolicy`）、Pod **Agent Identity** SPIFFE 認証情報、**Auth Manager** 3-legged OAuth（`adk/v2/auth/gcp`）、`INC-409` に対するライブ **Model Armor** プロンプトインジェクションブロック、MCP `readOnlyHint`/`destructiveHint` ポリシー適用、および `0`-トークンのスナップショット監査。
- 機密情報がマスクされた W3C **OpenTelemetry** GenAI スパンを **Cloud Trace** にエクスポートし、Pure Go の **Gemini platform** 自動評価器（`make eval`）でライブセッションを採点します。

## アジェンダ

| # | セクション | 分 | 構築・学習する内容 |
|---|---|---|---|
| 0 | [セットアップ](modules/00-setup/README.md) | 15 | ワンコマンドの `make setup`（または段階的な `make create-cluster`、均一 CPU プリフライト、クォータセーフな `ComputeClass`、Substrate `v1.0.0`、非同期ゲートウェイ/ランタイムブートストラップ、ライブ `prod-sim`、事前ビルド済み `sre-gateway`） |
| 1 | [Actor 境界](modules/01-actor-boundary/README.md) | 12 | キーレス ADK Go v2 **Incident Actor**（`v1`）、**Governed Broker**（`sre-gateway`）、Cloud コンソール **Incident Console**、ターン 1 のリポジトリクローンとトリアージ |
| 2 | [セッションとメモリ](modules/02-sessions-and-memory/README.md) | 15 | **Gemini Sessions** によるゼロウェイク `ListEvents`（`0 vCPU`）と **Gemini Memory Bank** によるロールアウト間（`v1` -> `v2`）および兄弟 Actor 間の記憶想起 |
| 3 | [Skill Registry](modules/03-skill-registry/README.md) | 12 | **Skill Registry** SHA-256 バンドル（`SKILL.md` + 診断スクリプト）と `SkillToolset` を介した再ビルド不要の `v1` -> `v2` ロールアウト |
| 4 | [Agent Registry、MCP & A2A](modules/04-agent-registry-mcp-a2a/README.md) | 14 | **Agent Registry** A2A Agent Card + MCP ディスカバリと `toolconfirmation` **Remediation Gate**（`0 vCPU` サスペンド -> 400 ms 未満でのレジューム） |
| 5 | [ゼロトラストガバナンス](modules/05-zero-trust-governance/README.md) | 14 | GKE `GCPAgentGateway` + `GCPAuthzPolicy`、Pod **Agent Identity**、**Auth Manager** 3LO、ライブ **Model Armor** ブロック（`INC-409`）、MCP `403`、`0`-トークンスナップショット監査 |
| 6 | [オブザーバビリティと評価](modules/06-observability-and-evals/README.md) | 10 | Cloud Trace 内の機密マスク済み W3C OpenTelemetry `gen_ai.*` トレース、Pure Go `make eval` 自動評価器、SCC 異常検出 |
| 7 | [まとめ](modules/07-wrap-up/README.md) | 3 | 本番アーキテクチャパターン、オプションの Ambient Mesh + Secure Web Proxy エグレスオーバーレイ、完全なクリーンアップ |

## 前提条件とクラスルームサイジング

- **クラスタフットプリント**: ワークショップの全 Pod リクエスト合計（`2× 250m / 1Gi` `WorkerPool`、`100m / 128Mi` `sre-gateway`、`50m / 64Mi` `ledger-api`、`50m / 64Mi` `ops-hub` = `700m` CPU / `2.25Gi` RAM）は、追加ノードなしで `2× c3-standard-4` クラスタ（または Skylake 固定の `2× n1-standard-4` クラスタ）上に直接スケジュールされます。
- **ローカルツール**: `gcloud`、`kubectl`、`go` 1.26+（`app/go.mod` から `go1.27` を取得する `GOTOOLCHAIN=auto` 付き、または `go` 1.27+）、`ko`、`jq`、`envsubst`、`curl`、`git`、`python3`。

## クイックスタート

ワンコマンドの自動セットアップ（均一 CPU の GKE `1.37+` クラスタを作成または再利用し、API を有効化し、IAM を構成し、Agent Substrate `v1.0.0` をインストールし、ローカルツールをビルドし、`prod-sim` をデプロイし、`sre-gateway` を事前ビルドし、モジュール 00 を検証します）:

```bash
git clone https://github.com/GoogleCloudPlatform/agent-substrate-workshop
cd agent-substrate-workshop/gemini-platform
export PROJECT_ID="$(gcloud config get-value project)"
export CLUSTER_LOCATION="us-central1-a"
make setup
export PATH="$PWD/bin:$PATH"
source scripts/env.sh
```

または、既存のクラスタに対して個別のセットアップステージを実行します:

```bash
cp workshop.env.example workshop.env   # PROJECT_ID と CLUSTER_LOCATION を設定
make create-cluster                    # オプション: 均一 CPU の GKE 1.37+ クラスタを作成
make preflight
make gcp
export PATH="$PWD/bin:$PATH"
source scripts/env.sh
make tools
make install-bg
make install-status                    # "install finished" まで待機 (Substrate + prod-sim をインストール)
make build-gateway
make verify MODULE=0
```

## リポジトリ構成

| パス | 説明 |
|---|---|
| `modules/NN-*/` | ステップバイステップのモジュールガイド、Kubernetes/Substrate マニフェストテンプレート、段階的な `solution/` ファイル |
| `modules/img/` | Cloud コンソール風の Apache-2.0 SVG アーキテクチャ図表（`01`〜`06`） |
| `codelabs/` | 統合版 DevSite Codelabs エディション（`ja.md` + `img/`、オプションのオーバーレイ付録を含む） |
| `qwiklabs/` | 統合版 Google Skills / Qwiklabs クラスルームエディション（`ja.md` + `img/`、コアモジュールのみ） |
| `instructor/` | イベント進行用 `runbook.md`（ベンチマーク、60 分/95 分カットライン、HotLab サイジング）と `troubleshooting.md` |
| `app/` | Go `1.27` モジュール: `cmd/ledger-api`、`cmd/ops-hub`、`cmd/ledger-verify`、`cmd/agent`、`cmd/sre-gateway`、`cmd/evalrunner` |
| `scripts/` | 自動化、レンダリング、SPIFFE 自動検出、モジュールごとの `verify/`、`catch-up.sh`、オフライン `scripts/test/` スイート |
| `docs/` | アーキテクチャ決定記録（`docs/adr/0001..0004`）とエージェントワークフロー規約（`docs/agents/`） |
| `DESIGN.md` | Incident Console 用の Google Cloud コンソールデザインシステム仕様書 |
| `GLOSSARY.md` | コード、UI、マニフェスト、カリキュラム文章全体で共通のユビキタスドメイン言語 |

## オフラインテスト

完全なオフライン Go およびシェル/衛生コントラクトスイートを実行します（クラスタやクラウド認証情報は不要）:

```bash
make test
```

## クリーンアップ

`make teardown YES=1` を実行すると、クラスタを維持したまま `ATESPACE`（`workshop-301`）、ネームスペース `workshop-301` および `prod-sim`、`ComputeClass/substrate-gvisor`、Cloud Storage の Actor スナップショットを削除します（`YES=1` を省略すると対話的な確認プロンプトが表示されます）。`ALL=1` を渡す（`make teardown ALL=1 YES=1`）と、スナップショットバケット、Artifact Registry リポジトリ、マネージドセッション/メモリランタイム、IAM バインディング、スナップショット転送サービスアカウントも削除されます。GKE クラスタを削除する前にすべての PersistentVolumeClaim を解放するには `make delete-cluster YES=1` を実行してください。

## ライセンスと免責事項

このプロジェクトは Apache License, Version 2.0 の下でライセンスされています。詳細については [LICENSE](LICENSE)、コントリビューションガイドラインについては [CONTRIBUTING.md](CONTRIBUTING.md) を参照してください。

このプロジェクトはデモンストレーションおよび教育ワークショップのみを目的としています。本番環境での使用を意図したものではありません。

本ワークショップにおける Google Cloud サービスの利用には、[Google Cloud 利用規約](https://cloud.google.com/terms) および [Google Cloud サービス固有の利用規約](https://cloud.google.com/terms/service-terms) が適用されます。

[Google Open Source Software Vulnerability Rewards Program](https://bughunters.google.com/open-source-security) の対象資格は、[Google Open Source Software Vulnerability Reward Program Rules](https://bughunters.google.com/about/rules/open-source/google-open-source-software-vulnerability-reward-program-rules) によって決定されます。
