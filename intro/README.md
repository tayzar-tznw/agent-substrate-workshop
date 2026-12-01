# Agent Substrate ワークショップ

素の GKE クラスタから始めて、[Agent Substrate](https://github.com/agent-substrate/substrate) 上で独自の AI エージェントフリートを構築・運用します。約 85 分間で、以下を実践します。

- Substrate をインストールし、各コンポーネントの役割を学びます。
- Go エージェントを構築し、Substrate の **Actor** として実行して、ワーカー間でサスペンドとレジュームを行います。
- 常時稼働のゲートウェイを介してエージェントをモデル（Gemini platform 上の Gemini）に接続し、エグレスをロックダウンします。
- リクエストパーキングとアイドルサスペンドを使って、2 台のワーカー上で 20 個のエージェントを実行します。
- Prometheus と Google Cloud コンソールのダッシュボードでフリートを監視します。

デプロイするものはすべて自分でビルドします。エージェント、ゲートウェイ、そして（ソースモードの場合は）Substrate 自体も、独自の Artifact Registry リポジトリに格納されます。

このワークショップでは課金対象のリソースを使用します。具体的には、2 台の `c3-standard-4` ノードを持つ GKE クラスタ、Substrate 同梱の Postgres 用 500 GiB 永続ディスク、および Cloud Monitoring、Cloud Storage、Artifact Registry です。終了後に削除できる専用のプロジェクトを使用してください。削除方法は以下の「クリーンアップ」セクションで説明します。

## アジェンダ

| # | セクション | 分 | 学べる内容 |
|---|---|---|---|
| 0 | [セットアップ](modules/00-setup/README.md) | 10 | Google Cloud の前提条件、バックグラウンドインストールの開始 |
| 1 | [アーキテクチャツアー](modules/01-architecture/README.md) | 10 | Actor と Pod の違い、ateapi、atelet、router、egress、CRD とレコード |
| 2 | [Hello Actor](modules/02-hello-actor/README.md) | 15 | WorkerPool、ActorTemplate とゴールデンスナップショット、Actor、ルーティングヘッダー |
| 3 | [サスペンドとレジューム](modules/03-suspend-resume/README.md) | 12 | MEMORY と VOLUMES スナップショット、永続ディレクトリ、テンプレートの不変性 |
| 4 | [エージェント化する](modules/04-make-it-an-agent/README.md) | 13 | ゲートウェイパターン、Workload Identity、デフォルト拒否のエグレス |
| 5 | [高密度集積とアイドル管理](modules/05-density-idle/README.md) | 10 | オーバーサブスクリプション、リクエストパーキング、アイドルサスペンダーの構築 |
| 6 | [フリートのオブザーバビリティ](modules/06-observe/README.md) | 12 | Substrate の OpenTelemetry とアプリメトリクス、PromQL、ダッシュボード、Actor ごとのログ |
| 7 | [まとめ](modules/07-wrap-up/README.md) | 3 | 実環境でのパターン、制限事項、オプションラボ |

オプションラボはクラスタへの変更規模が小さい順に並んでいるため、後のラボが前のラボを壊すことはありません（[まとめ](modules/07-wrap-up/README.md#さらに進む-オプションラボ) を参照）。
- [A — agent-substrate/env](optional/A-env/README.md)（ここから開始）、[B — google/ax](optional/B-ax/README.md)、[C](optional/C-what-counts-as-idle/README.md)、[D](optional/D-tags-clone-revert/README.md)、[E](optional/E-grpc-client/README.md) は独自のネームスペース内に留まります。
- [F](optional/F-observability-deep-dive/README.md)、[G](optional/G-hpa-workerpool/README.md)、[H](optional/H-agent-swarm/README.md)、[J](optional/J-credential-injection/README.md) は共有クラスタリソースを変更するため、クリーンアップ手順が含まれています。
- [I](optional/I-microvm/README.md) はネストされた仮想化（nested-virtualization）ノードプールとクラスタ全体の `SandboxConfig` を追加します。

## 前提条件
- **オーナー**ロールを持つ Google Cloud プロジェクトと、Workload Identity、マネージド OpenTelemetry、Managed Service for Prometheus が有効で、ノードの自動アップグレードなし、スポットノードなし、2× `c3-standard-4` ノード（`C3_CPUS` クォータが利用できない場合は `--min-cpu-platform="Intel Ice Lake"` 付きの `n2-standard-4` または `--min-cpu-platform="Intel Skylake"` 付きの `n1-standard-4`。ノード間で CPU プラットフォームが混在しワーカー間の `MEMORY` スナップショット復元が壊れるため、`e2-*` は使用しないでください）を備えた GKE **1.37+** クラスタ。`make preflight` はこれらすべての設定を検証します。まだクラスタがない場合は、[セットアップ](modules/00-setup/README.md) セクションでこれらの設定のクラスタを作成します。
- ローカルツール: `gcloud`、`kubectl`、`go` 1.27+、`ko`、`jq`、`envsubst`、`curl`、`git`、`python3`、および（ソースから Substrate をビルドする場合のみ）`buildx` を備えた実行中の Docker デーモン。Cloud Shell には `ko` 以外のすべてのツールが含まれています（`go install github.com/google/ko@v0.19.1` を実行し、`$(go env GOPATH)/bin` を `PATH` に追加してください）。
- Kubernetes の基礎知識。Substrate の事前知識は不要です。

比較として、[kubernetes-sigs/agent-sandbox](https://github.com/kubernetes-sigs/agent-sandbox) はエージェントセッションごとに 1 つの Pod を使い Substrate 統合なしで同様の課題を解決します。詳細な比較については [アーキテクチャツアー](modules/01-architecture/README.md) を参照してください。

## ワークショップの進め方
- **インストラクター主導:** セクションを順番に進めてください。遅れた場合は `make catch-up MODULE=N` を実行して環境をセクション `N` の開始状態に合わせ、そこから続行します。
- **セルフペース:** 同じ順序で進めてください。各セクションの終了後に `make verify MODULE=N` を実行して状態を確認します。よくある失敗については `instructor/troubleshooting.md` を参照してください。自分で `kubectl ate …` コマンドを実行する前に、（[セットアップ](modules/00-setup/README.md) セクションに示すように `agent-substrate-workshop/intro` から `export PATH="$PWD/bin:$PATH"` を実行して）`bin/` を `PATH` に追加してください。`make catch-up` はシェル環境を変更しません。
- **Qwiklabs（`GKE004` / `GKE005`）:** [`qwiklabs/ja.md`](qwiklabs/ja.md)（`CloudVLab/gcp-devrel-content` の `labs/gke004-kubecon-2026/` および `labs/gke005-agent-substrate-intro/` と同期）を使用します。ラボ起動時にクラスタ、GCP リソース、ダッシュボード、および `ate-system` コントロールプレーンが事前ウォームアップされているため、受講者はセットアップで `.prewarm/workshop-prewarm.tar.gz` を展開し、[アーキテクチャツアー](modules/01-architecture/README.md) でコントロールプレーンを検査して、[Hello Actor](modules/02-hello-actor/README.md) から構築を開始します。

## クイックスタート
```bash
git clone https://github.com/GoogleCloudPlatform/agent-substrate-workshop
cd agent-substrate-workshop/intro
cp workshop.env.example workshop.env     # PROJECT_ID と CLUSTER_LOCATION を設定
make preflight
export PATH="$PWD/bin:$PATH"             # インストール中に `kubectl ate` が bin/ に配置されます
make help                                # すべてのターゲットを一覧表示
```

## リポジトリ構成

| パス | 説明 |
|---|---|
| `modules/NN-*/` | ガイド: セクションごとの README、使用するマニフェスト、完成版の `main.go` |
| `codelabs/` | 統合版 Codelabs エディション（`ja.md`、オプションラボ付録を含む）および図表（`img/`） |
| `qwiklabs/` | 統合版 Qwiklabs エディション（`ja.md`、事前ウォームアップ済みコアフロー）および図表（`img/`） |
| `app/` | Go コード: `cmd/agent`（あなたが編集）、`cmd/gateway`、`cmd/egressctl` |
| `scripts/` | `make` が実行するスクリプト。`verify/` は各セクションの終了状態をチェックします |
| `observability/` | ダッシュボード JSON、PodMonitoring、Prometheus UI、サンプルクエリ |
| `optional/` | ワークショップ後ラボ |
| `instructor/` | 進行手順書（タイムスケジュール、カットライン、事前確認）とトラブルシューティング |

## バージョン
Substrate は急速に進化しています。このワークショップでは `workshop.env` の `SUBSTRATE_REF` で特定のコミットを固定しています。`SUBSTRATE_IMAGE_REPO` と `SUBSTRATE_IMAGE_TAG` を設定すると公開済みイメージを使用し、設定しない場合はソースからビルドします。次回のイベントで検証済みのリファレンスはランブックに記載されています。このワークショップには GKE 1.37 以降が必要であり、`make preflight` はそれより古いバージョンを拒否します。

## クリーンアップ
`make teardown` は、クラスタ、バケット、Artifact Registry リポジトリを残したまま、ワークショップの Atespace、ネームスペース、ダッシュボード（ワークショップダッシュボードと Substrate の 3 つのダッシュボード）、およびスナップショットを削除します。`YES=1` を設定しない限り確認プロンプトが表示されます。`YES=1 scripts/teardown.sh --all` を実行すると、バケット、Artifact Registry リポジトリ、`make gcp` がワークショップネームスペース用に作成したプロジェクト IAM バインディング、およびスナップショット転送サービスアカウントも削除されますが、GKE クラスタ自体は削除されません。詳細は [まとめ](modules/07-wrap-up/README.md#クリーンアップ) を参照してください。

このワークショップ専用に作成したプロジェクトであれば、プロジェクトごと削除するのが最も簡単で完全なクリーンアップ方法です。そうでない場合は `make teardown ALL=1` を実行してから `make delete-cluster` を実行してください。これにより、クラスタの PersistentVolumeClaim が先に削除されるため、ディスク（Substrate の Postgres ボリュームを含む）がクラスタより長く残るのを防げます。インストラクター主導のイベントでは、インストラクターがプロビジョニングしたクラスタを削除する前に確認してください。

## ライセンスと免責事項

このプロジェクトは Apache License, Version 2.0 の下でライセンスされています。詳細については [LICENSE](LICENSE)、コントリビューションガイドラインについては [CONTRIBUTING.md](CONTRIBUTING.md) を参照してください。

このプロジェクトはデモンストレーションのみを目的としています。本番環境での使用を意図したものではありません。

本ワークショップにおける Google Cloud サービスの利用には、[Google Cloud 利用規約](https://cloud.google.com/terms) および [Google Cloud サービス固有の利用規約](https://cloud.google.com/terms/service-terms) が適用されます。

[Google Open Source Software Vulnerability Rewards Program](https://bughunters.google.com/open-source-security) の対象資格は、[Google Open Source Software Vulnerability Reward Program Rules](https://bughunters.google.com/about/rules/open-source/google-open-source-software-vulnerability-reward-program-rules) によって決定されます。
