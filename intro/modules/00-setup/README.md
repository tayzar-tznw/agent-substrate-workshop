# セットアップ (10 min)

このセクションのゴールは、ワークショップをあなたの Google Cloud プロジェクトに向け、Substrate に必要なクラウドリソースを作成し、バックグラウンドで Substrate のインストールを開始することです。アーキテクチャツアーを進めている間にインストールが完了します。
このセクションで独自のクラスタを作成する場合は、約 20 分を見込んでください。

## 必要なもの
- **オーナー**ロールを持つ Google Cloud プロジェクトと、そのプロジェクト内の GKE **1.37+** クラスタ。クラスタには Workload Identity、マネージド OpenTelemetry、Managed Service for Prometheus が有効になっており、ノードの自動アップグレードなし（または有効なメンテナンス除外設定）、スポットノードなし、ノードプール内の全ノードで均一な CPU プラットフォームが必須です（`e2-*` はノード間で Intel と AMD のプラットフォームが混在し、ワーカーをまたぐ gVisor の `MEMORY` スナップショット復元が壊れるため使用しないでください）。インストラクターが作成したクラスタを使用するか、以下のステップ 3 で新規に作成してください。
- そのクラスタを指すように設定された `kubectl`（`kubectl config current-context`）。
- ローカルにインストールされたツール: `gcloud`、`kubectl`、`go` 1.27+、`ko`、`jq`、`envsubst`（gettext）、`curl`、`git`、`python3`。
  `buildx` を備えた実行中の **Docker** デーモンが必要になるのは、ソースから Substrate をビルドする場合（`SUBSTRATE_IMAGE_REPO` が空の場合）のみです。
  Cloud Shell には `ko` 以外のすべてのツールが含まれています。`go install github.com/google/ko@v0.19.1` を実行し、`$(go env GOPATH)/bin` を `PATH` に追加してください。

## 手順

1. **Cloud Shell をアクティブにする。** Google Cloud コンソールを開き、右上のツールバーにある **Cloud Shell をアクティブにする**（Activate Cloud Shell）をクリックして Cloud Shell（`ko` 以外の必要なツールがすべて揃ったブラウザ内の独立した VM）を起動し、このラボのすべてのコマンドをそこから実行します。最初に `ko` をインストールし、`$(go env GOPATH)/bin` を `PATH` に追加します。
   ```bash
   go install github.com/google/ko@v0.19.1
   export PATH="$(go env GOPATH)/bin:$PATH"
   echo 'export PATH="$(go env GOPATH)/bin:$PATH"' >> ~/.bashrc
   ```
2. **ワークショップリポジトリをクローンする。** リポジトリをクローンし、`intro/` ワークショップディレクトリに移動します。
   ```bash
   git clone https://github.com/GoogleCloudPlatform/agent-substrate-workshop
   cd agent-substrate-workshop/intro
   ```
3. **GKE クラスタを作成する（インストラクターが事前に作成していない場合）。** プロジェクトにすでにクラスタがある場合（`gcloud container clusters list`）は、ステップ 4 にスキップしてください。そうでない場合は、Workload Identity、マネージド OpenTelemetry、Managed Service for Prometheus、`100 GB` の `pd-balanced` ブートディスク（`atelet` の `/var/lib/ate` イメージおよびチェックポイント保存用）、およびワークショップ中のノード自動アップグレードをブロックする 48 時間のメンテナンス除外設定を備えたゾーン GKE 1.37 クラスタを作成します。
   ```bash
   export PROJECT_ID="YOUR_PROJECT_ID"
   export CLUSTER_LOCATION="us-central1-a"
   export CLUSTER_NAME="ate-cluster"

   gcloud services enable \
     container.googleapis.com \
     monitoring.googleapis.com \
     logging.googleapis.com \
     cloudtrace.googleapis.com \
     --project "$PROJECT_ID"
   gcloud beta container clusters create "$CLUSTER_NAME" \
     --project "$PROJECT_ID" \
     --location "$CLUSTER_LOCATION" \
     --release-channel rapid \
     --cluster-version 1.37 \
     --machine-type c3-standard-4 \
     --disk-type pd-balanced \
     --disk-size 100 \
     --num-nodes 2 \
     --workload-pool "$PROJECT_ID.svc.id.goog" \
     --enable-managed-prometheus \
     --managed-otel-scope=COLLECTION_AND_INSTRUMENTATION_COMPONENTS

   gcloud container clusters update "$CLUSTER_NAME" \
     --project "$PROJECT_ID" \
     --location "$CLUSTER_LOCATION" \
     --add-maintenance-exclusion-name workshop-freeze \
     --add-maintenance-exclusion-start "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
     --add-maintenance-exclusion-end "$(date -u -d '+2 days' +%Y-%m-%dT%H:%M:%SZ 2>/dev/null || date -u -v+2d +%Y-%m-%dT%H:%M:%SZ)" \
     --add-maintenance-exclusion-scope no_minor_or_node_upgrades
   ```
   プロジェクトに `c3-standard-4` 用の `C3_CPUS` クォータがない場合は、代わりに `--machine-type n2-standard-4 --min-cpu-platform="Intel Ice Lake"`（または `--machine-type n1-standard-4 --min-cpu-platform="Intel Skylake"`）を使用してください。`e2-standard-4` はノード間で CPU プラットフォームが混在し、ワーカー間の `MEMORY` スナップショット復元が壊れるため、**絶対に**使用しないでください。

   クラスタの作成には数分かかります。待っている間に、Google Cloud コンソールの **Kubernetes Engine** > **クラスタ** で進行状況を確認しつつ、次のセクション「アーキテクチャツアー」の「周囲を確認する」（ステップ 8 のインストール完了が必要）の手前までを読み進めてください。
4. **環境変数とクラスタ認証情報を設定する。** サンプルファイルから `workshop.env` を生成し、`PROJECT_ID`、`CLUSTER_LOCATION`（`gcloud container clusters list` で確認したクラスタの正確なゾーンまたはリージョン。たとえば `us-central1-a` のようなゾーンクラスタは `us-central1` とは一致しません）、および `CLUSTER_NAME` を設定して、クラスタ用の `kubectl` 認証情報を取得します。`REGION` は `us-central1` のままにしておきます。これはゾーンではなくリージョンであり、スナップショットバケットと Artifact Registry リポジトリの配置先を指定します。他のすべての変数には動作するデフォルト値が設定されています。
   ```bash
   # If you skipped Step 3, set these to match `gcloud container clusters list`:
   export PROJECT_ID="${PROJECT_ID:-YOUR_PROJECT_ID}"
   export CLUSTER_LOCATION="${CLUSTER_LOCATION:-us-central1-a}"
   export CLUSTER_NAME="${CLUSTER_NAME:-ate-cluster}"

   sed \
     -e "s|^PROJECT_ID=.*|PROJECT_ID=${PROJECT_ID}|" \
     -e "s|^CLUSTER_NAME=.*|CLUSTER_NAME=${CLUSTER_NAME}|" \
     -e "s|^CLUSTER_LOCATION=.*|CLUSTER_LOCATION=${CLUSTER_LOCATION}|" \
     workshop.env.example > workshop.env
   gcloud container clusters get-credentials "$CLUSTER_NAME" \
     --location "$CLUSTER_LOCATION" \
     --project "$PROJECT_ID"
   ```
5. **事前チェック（preflight）を実行する。** ローカルツールおよびクラスタのバージョン、Workload Identity、マネージド OpenTelemetry、ノードプール設定を検証します。続行する前に、スクリプトが指摘した問題をすべて修正してください。
   ```bash
   make preflight
   ```
6. **Google Cloud リソースを作成する。** スナップショット用の Cloud Storage バケット、コンテナイメージ用の Artifact Registry リポジトリ、および Substrate コンポーネント、ゲートウェイ、Prometheus UI 用の IAM バインディングを作成します。このスクリプトは、プロジェクト全体ではなく、その単一のリポジトリに対してのみイメージのプルアクセス権（`roles/artifactregistry.reader`）を付与します。
   ```bash
   make gcp
   ```
7. **`bin/` を `PATH` に追加する。** インストーラは `kubectl ate` プラグインを `bin/kubectl-ate` にビルドします。`make` ターゲットはこれを自動的に見つけますが、`make install-status` や「Hello Actor」セクション以降では、シェルの `PATH` 上に `kubectl ate` が必要になります。`agent-substrate-workshop/intro` から次のコマンドを実行して、`bin/` を現在のシェルに追加し、`~/.bashrc` に永続化してください。
   ```bash
   export PATH="$PWD/bin:$PATH"
   echo 'export PATH="'"$PWD"'/bin:$PATH"' >> ~/.bashrc
   ```
   （ローカルで `zsh` を使用している場合は `~/.zshrc` にも同じ行を追加してください。direnv を使用している場合は、このディレクトリの `.envrc` ファイルに `PATH_add bin` を追加してください。）
   Cloud Shell が再接続された場合や新しいタブを開いた場合は、`agent-substrate-workshop/intro` に `cd` して `source scripts/env.sh` を実行してください。これにより `workshop.env` が読み込まれ、`bin/` が再び `PATH` に追加されます。
8. **バックグラウンドでインストールを開始する。** このターゲットは `SUBSTRATE_REF` で Substrate をクローンし、`kubectl ate` をビルドし、`ate-system` をデプロイし、コントロールプレーンと一致するワーカーイメージを固定し、ルーターのパーク済みリクエスト予算（parked-request budget）とシャットダウン猶予期間を延長します。
   ```bash
   make install-bg
   make install-status     # check progress at any time; the install takes about 5–10 minutes
   ```
   インストールが完了すると、`kubectl ate --help` が動作するようになります。`make verify MODULE=0` を実行すると、`bin/` が `PATH` に含まれていることも検証されます。
9. **ダッシュボードを作成する。** Cloud Monitoring にワークショップダッシュボードと Substrate の 3 つのダッシュボードを作成します。「フリートのオブザーバビリティ」セクションまでデータは空のままですが、今作成しておくことでそのセクションに到達したときにはすでにデータが流れ始めています。
   ```bash
   make dashboards
   ```
10. **ローカルツールをビルドする。** 「エージェント化する」セクションで使用する `bin/egressctl` をビルドします。
    ```bash
    make tools
    ```

## 何が起きたのか
- `workshop.env` は設定のために編集する唯一のファイルです。スクリプトは生成された状態（イメージダイジェスト、Substrate バージョン、トークン）を `.workshop/` に書き込みますが、このディレクトリは Git で無視されます。
- Substrate には Google Cloud から 3 つの要素が必要です。スナップショット用の **Cloud Storage バケット**、コンポーネントがそのバケットに書き込むための **Workload Identity**、および Substrate がすべての Actor に ID を付与するために使用する Pod 証明書と ClusterTrustBundles をサポートする **GKE クラスタバージョン**です。

## チェックポイント
```bash
make verify MODULE=0
```

**行き詰まったら:** これらすべての手順をフォアグラウンドで実行するには `make catch-up MODULE=1` を実行し、[トラブルシューティングガイド](../../instructor/troubleshooting.md) も参照してください。

次へ: [アーキテクチャツアー](../01-architecture/README.md)
