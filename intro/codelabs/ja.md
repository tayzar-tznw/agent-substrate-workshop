---
id: agent-substrate
summary: ベア GKE クラスタから始めて、Agent Substrate 上で独自の AI エージェントフリートを構築および運用します。
authors: Mofi Rahman, Olivier Bourgeois
categories: GKE, Gemini platform, Agent Substrate
tags: GKE, Gemini, Agent Substrate
feedback_link: https://github.com/googlecodelabs/feedback/issues/new?title=[agent-substrate]:&labels[]=content-platform&labels[]=cloud
analytics_account: UA-66226300-1
keywords: event:KubeConNA2026,docType:Codelab,skill:Intermediate,language:GoLang,category:Cloud,category:AiAndMachineLearning,product:GoogleKubernetesEngine,product:AgentPlatform

---

# 信頼できないコードをセキュアなランタイムで実行: Kubernetes 上の Agent Substrate

## はじめに
Duration: 02:00

このワークショップでは、ベア GKE クラスタから始めて、[Agent Substrate](https://github.com/agent-substrate/substrate) 上で独自の AI エージェントフリートを構築および運用します。約 85 分間で以下のことを行います。

- Substrate をインストールし、各コンポーネントの役割を学びます。
- Go エージェントをビルドし、Substrate の **Actor** として実行し、ワーカー間でサスペンドとレジュームを行います。
- 常時稼働のゲートウェイを介してエージェントをモデル（Gemini platform 上の Gemini）に接続し、その下り（egress）通信をロックダウンします。
- リクエストパーキングとアイドルサスペンドを用いて、2 台のワーカー上で 20 個のエージェントを実行します。
- Prometheus と Google Cloud コンソールのダッシュボードでフリートを監視します。

デプロイするものはすべて自分でビルドします。エージェント、ゲートウェイ、および（ソースモードの場合は）Substrate 自体も、あなた自身の Artifact Registry リポジトリに格納されます。

このワークショップでは課金対象のリソースを使用します。具体的には、2 台の `c3-standard-4` ノードと Substrate にバンドルされた Postgres 用の 500 GiB 永続ディスクを備えた GKE クラスタ、さらに Cloud Monitoring、Cloud Storage、Artifact Registry を使用します。完了後に削除できる専用のプロジェクトを使用してください。削除方法は「まとめ」セクションの「クリーンアップ」手順に示されています。

### 前提条件
- **オーナー**ロールを持つ Google Cloud プロジェクトと、Workload Identity、マネージド OpenTelemetry、Managed Service for Prometheus が有効で、ノードの自動アップグレードなし、スポットノードなし、および 2 台の `c3-standard-4` ノードを備えた GKE **1.37+** クラスタ。まだクラスタがない場合は、「セットアップ」セクションでこれらの設定を備えたクラスタを作成します。
- Kubernetes に関する基本的な知識。Substrate に関する事前知識は不要です。

## セットアップ
Duration: 10:00

このセクションのゴールは、ワークショップをあなたの Google Cloud プロジェクトに向け、Substrate に必要なクラウドリソースを作成し、バックグラウンドで Substrate のインストールを開始することです。アーキテクチャツアーを進めている間にインストールが完了します。
このセクションで独自のクラスタを作成する場合は、約 20 分を見込んでください。

### 必要なもの
- **オーナー**ロールを持つ Google Cloud プロジェクトと、そのプロジェクト内の GKE **1.37+** クラスタ。クラスタには Workload Identity、マネージド OpenTelemetry、Managed Service for Prometheus が有効になっており、ノードの自動アップグレードなし（または有効なメンテナンス除外設定）、スポットノードなし、ノードプール内の全ノードで均一な CPU プラットフォームが必須です（`e2-*` はノード間で Intel と AMD のプラットフォームが混在し、ワーカーをまたぐ gVisor の `MEMORY` スナップショット復元が壊れるため使用しないでください）。インストラクターが作成したクラスタを使用するか、以下のステップ 3 で新規に作成してください。
- そのクラスタを指すように設定された `kubectl`（`kubectl config current-context`）。
- ローカルにインストールされたツール: `gcloud`、`kubectl`、`go` 1.27+、`ko`、`jq`、`envsubst`（gettext）、`curl`、`git`、`python3`。
  `buildx` を備えた実行中の **Docker** デーモンが必要になるのは、ソースから Substrate をビルドする場合（`SUBSTRATE_IMAGE_REPO` が空の場合）のみです。
  Cloud Shell には `ko` 以外のすべてのツールが含まれています。`go install github.com/google/ko@v0.19.1` を実行し、`$(go env GOPATH)/bin` を `PATH` に追加してください。

### 手順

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
3. **GKE クラスタを作成する（インストラクターが事前に作成していない場合）。** プロジェクトにすでにクラスタがある場合（`gcloud container clusters list`）は、ステップ 4 にスキップしてください。そうでない場合は、Workload Identity、マネージド OpenTelemetry、Managed Service for Prometheus、100 GB の `pd-balanced` ブートディスク（`atelet` の `/var/lib/ate` イメージおよびチェックポイント保存用）、およびワークショップ中のノード自動アップグレードをブロックする 48 時間のメンテナンス除外設定を備えたゾーン GKE 1.37 クラスタを作成します。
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

### 何が起きたのか
- `workshop.env` は設定のために編集する唯一のファイルです。スクリプトが生成する状態（イメージダイジェスト、Substrate のバージョン、トークン）は `.workshop/` に書き込まれ、Git からは無視されます。
- Substrate は Google Cloud から 3 つのものを必要とします。スナップショット用の **Cloud Storage バケット**、コンポーネントがそのバケットに書き込めるようにするための **Workload Identity**、およびすべての Actor にアイデンティティを付与するために Substrate が使用する Pod 証明書と ClusterTrustBundle をサポートする **GKE クラスタバージョン**です。

### チェックポイント
```bash
make verify MODULE=0
```

**行き詰まったら:** `make catch-up MODULE=1` を実行してこれらすべての手順をフォアグラウンドで実行し、[トラブルシューティング](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/intro/instructor/troubleshooting.md)を参照してください。

## アーキテクチャツアー
Duration: 10:00

このセクションのゴールは、Agent Substrate を使用する前に、各パーツが何をするのかを学ぶことです。インストールが完了するのを待ちながら（`make install-status`）、稼働中のシステムを検査します。

### なぜエージェントごとに Pod を立てないのか？

エージェントはその生涯の大半を、ユーザー、モデル、またはツールの応答を**待つ**ことに費やします。エージェントごとに Pod を割り当てると、そのアイドル時間中ずっと CPU とメモリを予約し続けることになり、Pod を削除するとエージェントのメモリが失われてしまいます。
Substrate はエージェントを **Actor** として実行します。Actor はサンドボックス化されたプロセスであり、Substrate はメモリを保持したまま Actor を**サスペンド**（Cloud Storage にチェックポイント保存してスロットを解放）し、*任意の*ワーカー上で（多くの場合約 1 秒程度で）**レジューム**できます。少数のワーカー Pod で多数の Actor を処理できます。

> **[kubernetes-sigs/agent-sandbox](https://github.com/kubernetes-sigs/agent-sandbox) との比較:**
> `agent-sandbox` は Substrate との統合を持たない別プロジェクトであり、各サンドボックスに専用の Pod を割り当てます。
>
> | agent-sandbox | Agent Substrate | 違い |
> |---|---|---|
> | Sandbox（1 つの Pod） | Actor（ワーカー内の 1 つのプロセス） | 多数の Actor が少数のワーカーを共有 |
> | SandboxTemplate | ActorTemplate | Substrate はテンプレートの**ゴールデンスナップショット（Golden Snapshot）**を取得 |
> | SandboxWarmPool | WorkerPool | ワーカーは汎用であり、どのワーカーでも一致するテンプレートのどの Actor でも実行可能 |
> | SandboxClaim | Actor の作成 / レジューム | レジュームはディスクだけでなくメモリも復元 |
> | Suspend = 0 へのスケール: Pod を削除し、PVC を保持してレジューム時に再アタッチ | Suspend = メモリとディスクを Cloud Storage にチェックポイント保存 | 多数の Actor が少数の汎用ワーカーを共有し、サスペンドされた Actor はそのうちの*任意の*ワーカーでレジューム可能 |
>
> 名前の重複に注意してください。Substrate にも `SandboxConfig` という CRD がありますが、これは gVisor および microVM ランタイムを設定するものです。
>
> **[AX (`google/ax`)](https://github.com/google/ax) はどこに位置づけられるのか？**
> Substrate は**ランタイムとサンドボックス**のレイヤーです。内部で何が動いているかを気にすることなく、共有ワーカー全体で Actor プロセスの分離、スナップショット、ルーティング、およびサスペンド／レジュームを行います。**AX（Agent eXecutor）** は、Substrate の上に構築された、より高レベルの `kubectl` スタイルの**コントロールプレーン**（`ax.io/v1alpha1`）です。`Workspace`（Git リポジトリ、ファイル、MCP サーバー、スキル）、`Task`（イメージ、コマンド、リソース）、および `Model` を宣言すると、AX がそれらを「Hello Actor」から「高密度集積とアイドル管理」までであなたが手作業で構築する Substrate の `ActorTemplate` と `Actor` レコードにコンパイルします（[オプションラボ B](#9) ではこのクラスタ上で AX を実行します）。

### コンポーネントの構成

![アーキテクチャ図](img/01-architecture.svg)

| コンポーネント | 役割 |
|---|---|
| **ateapi** | コントロール API（gRPC）。`kubectl ate` やあなた自身のコードがこれを呼び出して、Actor の作成、サスペンド、レジューム、削除を行います。`ActorTemplate` を作成すると、`ateapi` はテンプレートが使用可能になる前にそのテンプレートのゴールデンスナップショット用 Actor を一度実行するよう指示します。 |
| **Postgres** | Substrate のレコード（atespace、テンプレート、Actor、ワーカー、タグ）を保存します。**これらは Kubernetes オブジェクトではありません。** |
| **atecontroller** | `WorkerPool` CRD をワーカー Pod（プールごとに 1 つの Kubernetes `Deployment`）にリコンサイルし、各 Pod を Worker として `ateapi` に登録します。 |
| **atelet** | 各ワーカー上で動作します。gVisor サンドボックス内で Actor を起動し、Cloud Storage との間でスナップショットと復元を行います。 |
| **atenet-router** | フロントドアです。`ate-target-actor` ヘッダーを使用して HTTP リクエストをルーティングします。ターゲットの Actor がサスペンドされている場合、ルーターは**リクエストをパーク（一時停止）し、Actor をレジュームしてからリクエストを転送します**。 |
| **atenet-egress** | Actor からのすべてのアウトバウンド接続をプロキシします。**デフォルトでトラフィックを拒否**し、`EgressPolicy` によって特定の宛先のみを開放します。 |
| **k8s-credential-provider** | `https` の `EgressPolicy` ルールがヘッダーを注入する際（オプションラボ J）、`atenet-egress` のために Kubernetes Secret から `ate-secret://k8s.io/…` 参照を解決します。特定のネームスペースを許可するまでデフォルトでアクセスを拒否します。 |
| **podcertcontroller** | Actor とコンポーネントが暗号学的 ID を持てるように証明書を発行します。クライアントは `ClusterTrustBundle` を通じて `ateapi` を信頼します。 |
| **ate-idp-server** | 証明書利用者（relying party）が Actor の JWT を検証するために使用する公開 OIDC ディスカバリドキュメントと JWKS を配信します。 |

**CRD とレコードの対比**

| Kubernetes CRD (`kubectl get`) | Substrate レコード (`kubectl ate get`) |
|---|---|
| WorkerPool, SandboxConfig, CSIDriverConfig | Atespace, ActorTemplate, Actor, Worker, Tag |

`EgressPolicy` も Substrate レコードであり、Actor ごとに 1 つのポリシーが存在します（`kubectl ate get egress-policy NAME -a workshop`）。「エージェント化する」セクションでは、セットアップでビルドしたワークショップの `egressctl` ツールを使ってポリシーを適用します。このツールを使うと、1 つのポリシーファイルをすべての Actor に一度に適用できます。

**atespace** はレコードに対する Substrate のテナンシー境界であり、Kubernetes の namespace に似ていますが Actor 向けのものです。Kubernetes の namespace とは別物です。あなたの `WorkerPool` は Kubernetes namespace `workshop` にあり、あなたの Actor は atespace `workshop` に存在します。

### 周囲を確認する

まず、セットアップで開始したバックグラウンドインストールが完了していることを確認します（`Agent Substrate is ready` と出力されるまで `make install-status` を再実行してください）。

```bash
make install-status                              # repeat until "Agent Substrate is ready"
```

インストールの準備ができたら、コントロールプレーンとクラスタリソースを検査します。

```bash
kubectl -n ate-system get deploy,ds,sts,svc
kubectl get crd | grep ate.dev
kubectl get sandboxconfigs                       # gvisor-default — the runtime profile actors use
kubectl get clustertrustbundles -l podcert.ate.dev/canarying=live
kubectl -n ate-system get deploy atenet-egress   # the egress proxy (used in "Make it an agent")
kubectl ate get atespaces
kubectl ate get workers -n workshop              # none yet — "Hello actor" creates a WorkerPool
cat .workshop/worker-image                       # the worker build that matches your control plane
```

インストール完了直後には、`Terminating` 状態の余分な `atenet-router` Pod が見えることがあります。これは前のインスタンスがドレイン中の Pod です。インストーラがルーターに対してパーク済みリクエスト予算の延長と 120 秒の猶予期間をパッチ適用したことでローリングアップデートがトリガーされるためです。

すべての `kubectl ate` コマンドは `Warning: no --token-file given; acting as the shared identity system:serviceaccount:ate-system:ate-client rather than as yourself. Pass --token-file to act as yourself.` を出力します。これはこのワークショップでは想定どおりの動作です。`--token-file` を指定しない場合、`kubectl ate` は共有の `ate-client` ServiceAccount として動作し、デモが機能するようにインストーラがこれをグローバルオーナーに設定しています。

### 何が起きたのか
- コントロールプレーン（`ateapi`、`atecontroller`、Postgres）、データプレーン（各ワーカー内の `atelet`、ルーター、エグレスプロキシ）、および ID 基盤（`podcertcontroller`、`ClusterTrustBundle`）を検査しました。
- ワーカーイメージはコントロールプレーンと**同じビルド**から生成されている必要があります。インストールスクリプトはこのイメージを `.workshop/worker-image` に記録し、あなたの `WorkerPool` のバージョンが常に同期されるようにします。

### チェックポイント
```bash
make verify MODULE=1
```
**行き詰まったら:** `make catch-up MODULE=2` を実行してください。

## Hello Actor
Duration: 15:00

このセクションのゴールは、エージェントのイメージをビルドし、それを実行するためのワーカーを Substrate に与え、テンプレートを登録し、Actor を作成して、ルーター経由でリクエストを送信することです。

![Hello Actor シーケンス図](img/02-hello-actor.svg)

### 手順

1. **挨拶文をカスタマイズする。** `app/cmd/agent/main.go` を開き、`WORKSHOP(module-2)` を見つけて挨拶文を変更します。その後、イメージをビルドしてプッシュします。`ko` はダイジェスト固定のイメージ参照を出力し、`.workshop/agent-image` に保存します。
   ```bash
   make build-agent
   ```
   `ko` が `git doesn't contain any tags` や `git is in a dirty state … M app/cmd/agent/main.go` のような警告をログに出力することがあります。これらの警告はファイルを編集したばかりであるために発生する想定どおりのものであり、ビルド自体は正常に成功します。
2. **WorkerPool を作成する。** `WorkerPool` は Kubernetes CRD です。コントローラがこれを `atelet` を実行するワーカー Pod にリコンサイルします。
   ```bash
   scripts/render.sh modules/02-hello-actor/manifests/workerpool.yaml.tmpl   # inspect the rendered manifest
   scripts/render.sh modules/02-hello-actor/manifests/workerpool.yaml.tmpl | kubectl apply -f -
   kubectl -n workshop get pods -w          # press Ctrl+C when 2 Pods are Running
   kubectl ate get workers -n workshop
   ```
3. **atespace を作成する。** atespace は Substrate レコードのテナンシー境界です。
   ```bash
   kubectl ate create atespace workshop
   ```
4. **ActorTemplate を作成する。** `modules/02-hello-actor/manifests/template.yaml.tmpl` を確認してください。ここにはコンテナイメージ、Readiness Probe、スナップショット忠実度（`preferredFidelity`）、リソース制限（`cpuMillicores`、`memoryBytes`）、および 1 つの永続ディレクトリが定義されています。
   ```bash
   scripts/render.sh modules/02-hello-actor/manifests/template.yaml.tmpl | kubectl ate create actor-template -f -
   until kubectl ate get actor-template agent-v1 -a workshop -o json 2>/dev/null | jq -e '.status.goldenSnapshotStatus | (.goldenTag.name // .errorMessage)' >/dev/null; do sleep 3; done
   kubectl ate get actor-template agent-v1 -a workshop
   kubectl ate get actor-template agent-v1 -a workshop -o yaml    # inspect status.goldenSnapshotStatus.goldenTag.name
   ```
   ゴールデンスナップショットが作成されると `until` ループが終了し、次のコマンドの `GOLDEN TAG` 列に表示されます。約 5 分経っても終了しない場合は、`Ctrl+C` を押して[トラブルシューティングガイド](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/intro/instructor/troubleshooting.md)を確認してください。
   Substrate は空いているワーカー上でコンテナを一度起動し、`wakeupProbe`（`/readyz`）が成功するのを待ってからスナップショットを取得します。この**ゴールデンスナップショット（Golden Snapshot）**が、このテンプレートから作成されるすべての Actor の開始点となります。Actor を作成するときは、プロセスをコールドブートする代わりにこのスナップショットを復元します。
5. **Actor を作成する。**
   ```bash
   kubectl ate create actor hello --template=agent-v1 -a workshop
   kubectl ate get actors -a workshop
   ```
   `STATE` 列には `ACTOR_STATE_SUSPENDED` と表示されます。レコードは存在しますが、まだワーカー上では実行されていません。
6. **Actor にリクエストを送信する。** ルーターは `ate-target-actor` ヘッダーからターゲットの Actor を選択します。
   ```bash
   make forward-router                      # port-forwards atenet-router to localhost:8080
   curl -H 'ate-target-actor: workshop/hello' localhost:8080/
   curl -H 'ate-target-actor: workshop/hello' localhost:8080/
   curl -s -H 'ate-target-actor: workshop/hello' localhost:8080/state | jq
   kubectl ate get actors -a workshop       # RUNNING, with a worker assigned
   kubectl ate get workers -n workshop
   ```
   ルーターは最初のリクエストを**パーク**し、その間に `hello` をレジュームします。`mem` はメモリ内のリクエスト数をカウントします。エージェントがまだ永続ディレクトリを使用していないため、`disk=-1` となります（これは「サスペンドとレジューム」セクションで設定します）。

### 何が起きたのか
- **`WorkerPool`** はキャパシティ（事前に起動された汎用ワーカー Pod）を提供します。**`ActorTemplate`** は何を実行するかを定義します。**`Actor`** は独自の ID と状態を持つ個別のインスタンスです。Actor は Pod と 1:1 に対応しているわけではなく、選択されたプール内のどのワーカーでもそのテンプレートのどの Actor でも実行できます。
- `workload: workshop-agent` ラベルは 2 つの異なる目的を果たします。`WorkerPool` 上ではテンプレートの `workerSelector` がプールを選択するためにこれに一致させ、Pod テンプレート（`spec.template.labels`）上では Kubernetes がこれをワーカー Pod に付与することで `kubectl get pods -l workload=workshop-agent` で見つけられるようにします。
- `create actor` は軽量な操作です。ゴールデンスナップショットを指すデータベースレコードを書き込むだけです。Actor が最初に実行されるのは、リクエストが到着したときです。
- `kubectl ate` は **`ateapi`** を呼び出す `kubectl` プラグインです。Actor は etcd ではなく Postgres に格納されているため、`kubectl get actors` は存在しません。

### チェックポイント
```bash
make verify MODULE=2
```
**行き詰まったら:** `make catch-up MODULE=3` を実行してください。`agent-v1` またはその Actor が壊れた状態で存在する場合は、`make catch-up MODULE=3 RESET=1` を実行して削除し、ソリューションから再作成してください。

## サスペンドとレジューム
Duration: 12:00

このセクションのゴールは、サスペンド後に何が生き残るのか、スナップショットがどこへ保存されるのか、そしてルーターがどのようにして（場合によっては別のワーカー上に）Actor を復帰させるのかを確認することです。

![サスペンドとレジュームのフロー](img/03-suspend-resume.svg)

### パート A: フルメモリ・サスペンド（テンプレート `agent-v1`）

1. 状態をいくつか生成してから、ワーカー Pod とブート ID を確認します。
   ```bash
   for i in 1 2 3; do curl -s -H 'ate-target-actor: workshop/hello' localhost:8080/; done
   curl -s -H 'ate-target-actor: workshop/hello' localhost:8080/state | jq '{memCount, bootID}'
   kubectl ate get actors -a workshop       # check the WORKER POD column
   ```
   （サンドボックス内ではエージェントの `hostname` は常に `actor` になるため、どのワーカーがホストしているかを確認するには `WORKER POD` 列を使用してください。）ポートフォワードが停止していた場合は、`make forward-router` で再起動してください。
2. Actor をサスペンドし、ワーカーが解放されるのを確認します。
   ```bash
   kubectl ate suspend actor hello -a workshop
   kubectl ate get actors -a workshop       # SUSPENDED, no worker
   kubectl ate get workers -n workshop      # both workers free
   ```
3. Actor に別のリクエストを送信します。
   ```bash
   curl -s -H 'ate-target-actor: workshop/hello' localhost:8080/
   curl -s -H 'ate-target-actor: workshop/hello' localhost:8080/state | jq '{memCount, bootID}'
   ```
   `mem` は前回の続きから**カウントを継続**し、`bootID` は**同じ**ままです。プロセスは一度も再起動していません。Substrate がメモリを Cloud Storage にチェックポイント保存し、場合によっては別のワーカー上に復元したのです。ルーターのレジュームメトリクスは、「フリートのオブザーバビリティ」セクションのダッシュボードで確認できます。

### パート B: ディスクのみ・サスペンド（テンプレート `agent-v2`）

フルメモリスナップショットは強力ですが、サイズが大きくなることがあります。多くのエージェントはファイルだけを保持できれば十分です。`agent-v2` は **VOLUMES** 忠実度（`SNAPSHOT_FIDELITY_VOLUMES`）でサスペンドします。Substrate は永続ディレクトリのみを保存し、レジューム時にはプロセスをコールドブートします。

4. エージェントに永続ディレクトリを指定します。`app/cmd/agent/main.go` で `WORKSHOP(module-3)` を見つけ、`DataDir: "/data"` を設定します。その後、更新されたイメージをビルドします。
   ```bash
   make build-agent
   ```
5. `hello` を再度サスペンドします。新しいテンプレートを作成するには、ゴールデンスナップショット用 Actor を実行するための**空きワーカー**が必要であり、現在のプールには 2 台のワーカーがあります。新しいテンプレートと Actor を作成します。
   ```bash
   kubectl ate suspend actor hello -a workshop 2>/dev/null; kubectl ate get actors -a workshop
   diff modules/02-hello-actor/manifests/template.yaml.tmpl modules/03-suspend-resume/manifests/template.yaml.tmpl
   scripts/render.sh modules/03-suspend-resume/manifests/template.yaml.tmpl | kubectl ate create actor-template -f -
   until kubectl ate get actor-template agent-v2 -a workshop -o json 2>/dev/null | jq -e '.status.goldenSnapshotStatus | (.goldenTag.name // .errorMessage)' >/dev/null; do sleep 3; done
   kubectl ate get actor-template agent-v2 -a workshop
   kubectl ate create actor memo --template=agent-v2 -a workshop
   ```
6. 2 つ目のターミナルで Actor のログを追跡します（新しいタブが `$HOME` で開く場合は、先にワークショップのチェックアウトディレクトリに `cd` してください）。ログストリームはワーカーの移動や再起動をまたいで Actor を追跡します。
   ```bash
   source scripts/env.sh     # in the new terminal, from agent-substrate-workshop/intro: puts bin/ (kubectl ate) on PATH
   kubectl ate logs actor memo -a workshop -f
   ```
   出力の大部分は gVisor のランタイムログ（`cli.go`、`config.go` などのファイルからの JSON でラップされた `I…` や `W…` の行）です。エージェントの `agent listening …` という行に注目してください。`| grep -v '"message":"[IW][01]'`（または `| grep 'agent listening'`）を末尾に付けると、エージェントの出力だけをフィルタできます。
7. 状態を生成し、Actor をサスペンドしてから、別のリクエストを送信します。
   ```bash
   for i in 1 2 3; do curl -s -H 'ate-target-actor: workshop/memo' localhost:8080/; done
   kubectl ate suspend actor memo -a workshop
   curl -s -H 'ate-target-actor: workshop/memo' localhost:8080/
   ```
   今度はサスペンドによってメモリが破棄されたため、`mem=1` になります。一方、ファイルは `/data` にあるため、`disk` はカウントを継続しました。ブート ID は新しくなり、ログには新しい `agent listening` 行が表示されます。

### テンプレートは不変（イミュータブル）
`agent-v1` を編集する代わりに、`agent-v2` を作成しました。テンプレートのゴールデンスナップショットには、コンテナイメージ、コマンド、環境変数、**およびスナップショット取得時点のプロセスのメモリ**が焼き込まれます。これらの設定のいずれかを変更する場合は、新しいテンプレートバージョンが必要です。既存の Actor は割り当てられたテンプレートを保持するため、`hello` は引き続き `agent-v1` を実行します。

### 何が起きたのか

| 機能 | `preferredFidelity: MEMORY` (`hello`) | `preferredFidelity: VOLUMES` (`memo`) |
|---|---|---|
| サスペンド時に保存されるもの | メモリと `durableDir` | `durableDir` のみ |
| レジューム時の動作 | プロセスを復元（同じ `bootID`） | プロセスをコールドブート（新しい `bootID`） |
| スナップショットサイズ | メモリフットプリント相当 | 書き込まれたファイル相当 |
| 適している用途 | ウォームなインメモリコンテキストを持つエージェント | ディスク上に状態を保存するエージェント |

- Actor をサスペンドするとワーカーが解放され、次の Actor がそのワーカーを使用できるようになります。これが少数のワーカーで多数の Actor を処理する仕組みであり、「高密度集積とアイドル管理」セクションで詳しく探ります。
- ルーターは Actor が起動するまでリクエストをパークすることで、`curl` に対してレジュームを透過的に見せます。
- スケジューラが、サスペンド前と**同じ**ワーカーにレジュームされた Actor を割り当てることがあります。ワーカーが 2 台しかない環境では想定内の動作であるため、ワーカー Pod が変わらなかった場合でも `make verify MODULE=3` は失敗ではなく警告をログ出力します。

### チェックポイント
```bash
make verify MODULE=3
```
**行き詰まったら:** `make catch-up MODULE=4` を実行してください。`agent-v2` またはその Actor が壊れた状態で存在する場合は、`make catch-up MODULE=4 RESET=1` を実行して削除し、ソリューションから再作成してください。

## エージェント化する
Duration: 13:00

このセクションのゴールは、Actor に認証情報を渡すことなくモデルバックエンドを提供することです。常時稼働の**ゲートウェイ**がモデルへのアクセス権を保持し、デフォルト拒否の**エグレスポリシー（egress policy）**によって Actor がゲートウェイ以外には一切到達できないようにします。

![エージェントゲートウェイとエグレスのフロー](img/04-make-it-an-agent.svg)

### なぜゲートウェイを使うのか？
- **テンプレートの環境変数はリテラル値であり、すべてのスナップショットに焼き込まれます。** テンプレートに API キーを入れると、Substrate はそれを Cloud Storage に書き込み、すべてのクローンに含めてしまいます。
- Actor には Kubernetes ServiceAccount トークンが付与されません。ゲートウェイには付与されるため、ゲートウェイが **Workload Identity** を使用して Gemini を呼び出します。
- ゲートウェイは常時稼働で軽量です。一方、Actor はリソースを多く消費し、サスペンド可能な部分です。**プレゼンス（presence）**（常時稼働）と**コグニション（cognition）**（サスペンド可能）のこの分離こそが、Substrate 上の本番エージェントシステムを支える中核パターンです。

### 手順

1. **ゲートウェイをデプロイする。** ゲートウェイは `/v1/model`（Gemini を呼び出すか、`MOCK_LLM=true` の場合または Gemini 呼び出しが失敗した場合にモック応答を返す）と、`/chat/{actor}`（`ate-target-actor` ヘッダーを設定してルーターにリクエストを転送する）を提供します。
   ```bash
   make gateway
   make forward-gateway            # port-forwards the gateway to http://localhost:8081
   curl -s localhost:8081/v1/model -d '{"messages":[{"role":"user","content":"Say hi in five words"}]}' | jq
   ```
   `backend` にはどのモデルが応答したか（`gemini`）が表示されます。たとえば Workload Identity バインディングの伝播中に `403` エラーが発生するなどして Gemini の呼び出しに失敗した場合、ゲートウェイはそのリクエストに対して代わりにモックのフォールバックから応答します。その場合、`backend` は `mock-fallback` になり、`upstreamError` にプラットフォームが返した内容が報告されます。これにより、ステップ 3 でエージェントから返る `502` レスポンスがモデルではなくエグレスのブロックによるものであることが明確になります。応答が `mock-fallback` からのものである場合、`make verify MODULE=4` は失敗するため、`upstreamError` を確認するか、意図的にモックに切り替えてください（「モデルが利用できない場合」を参照）。
2. **モデルを呼び出すようにエージェントを設定し、ワーカーを 1 つ解放する。** まず `app/cmd/agent/main.go` を開き、`WORKSHOP(module-4)` コメントを見つけて、その下の行を `ModelURL: "",` から次のように変更します。
   ```go
   ModelURL: os.Getenv("MODEL_URL"),
   ```
   ファイルを保存します。次に、新しいテンプレートのゴールデンスナップショット用 Actor に空きワーカーを確保するために `memo` をサスペンドし、イメージをビルドします。`make build-agent` が前回のビルドとイメージが同じであるという警告を出した場合は、編集がまだ保存されていません。
   ```bash
   kubectl ate suspend actor memo -a workshop
   make build-agent
   cat modules/04-make-it-an-agent/manifests/template.yaml.tmpl     # note the MODEL_URL environment variable
   scripts/render.sh modules/04-make-it-an-agent/manifests/template.yaml.tmpl | kubectl ate create actor-template -f -
   until kubectl ate get actor-template agent-v3 -a workshop -o json 2>/dev/null | jq -e '.status.goldenSnapshotStatus | (.goldenTag.name // .errorMessage)' >/dev/null; do sleep 3; done
   kubectl ate get actor-template agent-v3 -a workshop
   kubectl ate create actor buddy --template=agent-v3 -a workshop
   ```
3. **チャットリクエストを送信し、失敗するのを観察する。**
   ```bash
   curl -s localhost:8081/chat/buddy -d '{"message":"What is Agent Substrate?"}'; echo
   ```
   リクエストは `502` エラー（`model call failed: …`）を返します。エージェントはゲートウェイに到達しようとしましたが、**エグレスはデフォルト拒否（deny-by-default）**であり、`buddy` にはポリシーがありません。エラーが「denied」ではなく `no such host` で終わるのは、サンドボックスの DNS が Actor のポリシーで許可されていないホスト名に対して NXDOMAIN を返すため、エージェントがゲートウェイのアドレスを名前解決できないからです。
4. **ゲートウェイへのトラフィックのみを許可する。**
   ```bash
   cat modules/04-make-it-an-agent/manifests/egress-gateway.yaml
   make egress POLICY=modules/04-make-it-an-agent/manifests/egress-gateway.yaml ACTOR=buddy
   scripts/egress.sh get --actor=buddy
   curl -s localhost:8081/chat/buddy -d '{"message":"What is Agent Substrate?"}' | jq
   ```
   `atenet-egress` は各 Actor のポリシーを数秒間キャッシュするため、直後の呼び出しではまだキャッシュされた状態に当たることがあります。必要に応じて一度リトライしてください。エグレスポリシーは Actor のライフサイクルとは独立して動作するため、新しいポリシーを有効にするために `buddy` をサスペンドしたりレジュームしたりする必要はありません。
   `EgressPolicy` は Substrate レコードであり、`kubectl ate get egress-policy buddy -a workshop -o yaml` で検査できます。どちらのコマンドでも `buddy` ではなく `metadata.name: default` と表示されます。これは、1 つの Actor が持つポリシーは最大 1 つであり、Substrate が固定名 `default` の下に保存して、それが属する Actor によって参照するためです。
   `make egress` が `kubectl ate create egress-policy` の代わりに `bin/egressctl`（`app/cmd/egressctl` にある約 100 行の Go クライアント）を実行しているのは、すでにポリシーが存在する場合に `create` が失敗し、`update` にはレコードの現在のメタデータが必要になるためです。
   比較として、`egress-open.yaml` はすべてのアウトバウンドトラフィックを許可します。本番環境での使用は避けてください。
5. **会話状態がサスペンド後も保持されることを確認する。**
   ```bash
   curl -s localhost:8081/chat/buddy -d '{"message":"My name is Sam. Remember it."}' | jq .reply
   curl -s localhost:8081/chat/buddy -d '{"message":"Give me one fun fact."}' | jq .reply
   kubectl ate suspend actor buddy -a workshop
   curl -s localhost:8081/chat/buddy -d '{"message":"What is my name?"}' | jq
   curl -s localhost:8081/actors/buddy/state | jq
   ```
   会話履歴は `/data/history.json` とメモリ内の両方に保存されており、どちらもサスペンドとレジュームのサイクルを越えて生き残ります。`turn` カウントも前回の続きから増加します。たとえモデルの最初の応答が「会話をまたいで記憶できない」と答えたとしても、「What is my name?」への応答が示すとおり、エージェントは毎ターン会話履歴全体を送信しています。

### モデルが利用できない場合
`MOCK_LLM=true make gateway` を実行するか、稼働中の Deployment を `kubectl -n workshop set env deploy/gateway MOCK_LLM=true` で更新してください。ワークショップのそれ以外の部分はすべて同じように動作します。一度ゲートウェイが起動すると、`make gateway` および `make catch-up` は稼働中の `MOCK_LLM` の値を保持します（`workshop.env` が設定するのは初期デプロイ時のみです）。元に戻すには `MOCK_LLM=false make gateway` を実行してください。

### 何が起きたのか
- Actor は**シークレットを一切保持しません**。Workload Identity がゲートウェイの Kubernetes ServiceAccount を `roles/aiplatform.user` にバインドしています。
- **エグレスは Actor ごと、かつデフォルト拒否です。** ポリシーのない Actor はアウトバウンド接続を一切開けません。ゲートウェイに限定したホスト名ルールが、この構成における最小権限アクセスを提供します。なお、ホスト名ルールは `/v1/model` だけでなくホスト全体（`gateway.workshop.svc.cluster.local`）へのアクセスを許可する点に注意してください。同じ Service が `/chat/{actor}`、`/actors/…`、`/metrics` も提供しているため、モデルエンドポイントに到達できる Actor はそれらのパスにも到達できてしまいます。本番デプロイでは `/v1/model` を専用の Service で提供し、そのホスト名のみを許可します。
- エグレスプロキシは数秒ごとに `ateapi` からポリシーを更新し、すべてのリクエストの `Host` ヘッダーを Actor の現在の `EgressPolicy` と照合します。ポリシーの更新は、サスペンド・レジューム・再起動を必要とせず、*実行中*の Actor の次のアウトバウンド呼び出しに即座に適用されます。
- ゲートウェイの `/chat/{actor}` エンドポイントは軽量な**フロントドア**として機能し、`ate-target-actor` ヘッダーを設定して、必要に応じてルーターが Actor をレジュームします。「高密度集積とアイドル管理」セクションでは、ゲートウェイがアイドル状態の Actor を*いつ*サスペンドすべきかも判断するようになります。

### チェックポイント
```bash
make verify MODULE=4
```
**行き詰まったら:** `make catch-up MODULE=5` を実行してください。`agent-v3` またはその Actor が壊れた状態で存在する場合は、`make catch-up MODULE=5 RESET=1` を実行して削除し、ソリューションから再作成してください。

## 高密度集積とアイドル管理
Duration: 10:00

このセクションのゴールは、2 台のワーカー上で 20 個のエージェントを実行し、複数の Actor が同時にワーカーを必要としたときに何が起きるかを観察し、Substrate がアプリケーションに委ねている唯一の要素である**「Actor がいつアイドル状態になったかを判断する」**仕組みを追加することです。

### 手順

1. **ワーカーを解放する。** まだ `RUNNING` のままワーカースロットを占有している `buddy` をサスペンドします。
   ```bash
   kubectl ate suspend actor buddy -a workshop
   kubectl ate get actors -a workshop
   ```
2. **Actor のスウォームを作成する。** 各 Actor は `agent-v3` のゴールデンスナップショットを指すデータベースレコードにすぎないため、Actor の作成は高速で軽量です。
   ```bash
   for i in $(seq -w 1 20); do kubectl ate create actor swarm-$i --template=agent-v3 -a workshop; done
   make egress POLICY=modules/04-make-it-an-agent/manifests/egress-gateway.yaml ALL=1
   kubectl ate get actors -a workshop
   ```
   `ALL=1` は現在存在するすべての Actor にポリシーを適用します。後から追加の Actor を作成した場合は、それらにもポリシーを適用する必要があります。また、`ALL=1` を使うと、モデルを一度も呼び出さない `hello` や `memo` にもポリシーが適用されます。このワークショップでは無害ですが最小権限の原則に反するため、本番環境では「エージェント化する」セクションで `buddy` に対して行ったように、テンプレート単位または Actor 単位でポリシーを適用してください。
3. **両方のワーカーを埋める。** ゲートウェイのポートフォワードが停止していた場合は、再起動してください（`make forward-gateway`）。
   ```bash
   curl -s localhost:8081/chat/swarm-01 -d '{"message":"hi"}' | jq -c '{turn, backend}'
   curl -s localhost:8081/chat/swarm-02 -d '{"message":"hi"}' | jq -c '{turn, backend}'
   kubectl ate get workers -n workshop
   ```
   これで両方のワーカーがビジー状態になりました。`ACTORS` 列にはそれぞれ `1/1000`、`CPU(MILLICORES)` 列には `1000/1000` と表示されます。
4. **3 つ目の Actor にリクエストを送信する。** *（オプション: インストラクター主導のセッションでは、インストラクターがこの手順を実演または解説する場合があります。）*
   ```bash
   time curl -s localhost:8081/chat/swarm-03 -d '{"message":"hi"}'; echo
   ```
   ルーターは空きワーカーを待つ間、リクエストを**パーク（一時停止）**します。60 秒のパーク済みリクエスト予算が切れると、ルーターは `503` エラーを返します。`swarm-01` と `swarm-02` はすでにレスポンスを返し終えていますが、依然として `RUNNING` 状態のままです。**Substrate が Actor を自動的にサスペンドすることは決してありません。** エージェントがアイドル状態なのか、思考中なのか、バックグラウンドのツール呼び出しを待っているのかを Substrate は判断できないためです。
5. **アイドル状態の Actor をサスペンドするようゲートウェイを設定する。** ゲートウェイはすべてのチャットターンをプロキシしているため、各 Actor が最後にリクエストを処理した時刻を把握しています。`IDLE_AFTER` を設定すると、ゲートウェイはその期間中処理中のリクエストがなかった `RUNNING` 状態の Actor をサスペンドします。
   ```bash
   kubectl -n workshop set env deploy/gateway IDLE_AFTER=3s
   kubectl -n workshop rollout status deploy/gateway   # wait for the rollout to complete
   make forward-gateway                                # restart the port-forward to the new gateway Pod
   while true; do clear; kubectl ate get actors -a workshop; sleep 1; done   # swarm-01 and swarm-02 suspend within ~5s; press Ctrl+C to exit
   ```
   実装については `app/internal/idle/idle.go` を参照してください。フロントドアがアクティビティトラッカーに通知を送り、バックグラウンドループ（合計約 200 行）が 1 秒ごと（`IDLE_CHECK_EVERY`）にチェックを行い、ゲートウェイ自身の ID を使って gRPC 経由で `SuspendActor` を呼び出しています。
6. **ワーカープールをオーバーサブスクライブする。** 2 台のワーカーに対して、4 つの Actor に同時にリクエストを送信します。
   ```bash
   for a in swarm-03 swarm-04 swarm-05 swarm-06; do
     (curl -s -o /dev/null -w "$a %{http_code} %{time_total}s\n" localhost:8081/chat/$a -d '{"message":"hi"}') &
   done; wait
   ```
   4 つすべてのリクエストが `200` を返します。2 つの Actor は即座に応答します。残りの 2 つのリクエストは、アイドルサスペンダーがワーカーを解放するまでルーターがパークし、約 5〜8 秒（3 秒のアイドル時間 + 次のチェックまで最大 1 秒 + サスペンドと復元 + 1〜2 秒のモデル呼び出し）で完了します。
7. **ゲートウェイをバイパスした処理を観察する**（オプション）。すべての Actor は `/work?steps=N` エンドポイントを公開しており、リクエスト中に 1 ステップあたり約 0.3 秒 CPU を消費します。`swarm-03` に約 18 秒かかる処理を依頼しますが、ゲートウェイを経由せずルーターに直接リクエストを送信してみます。
   ```bash
   make forward-router    # restart if the port-forward from "Hello actor" stopped
   curl -s -w '\nHTTP %{http_code} in %{time_total}s\n' -H 'ate-target-actor: workshop/swarm-03' 'localhost:8080/work?steps=60'
   ```
   このリクエストは 3〜5 秒後に `502` エラーで失敗します。リクエストがゲートウェイをバイパスしたため、ゲートウェイのトラッカーは `swarm-03` がアイドル状態であるとみなし、リクエストの途中でサスペンドしたためです。Substrate は実行中のループを含めサンドボックス全体を凍結しました。その処理は失われていません。次に何かが `swarm-03` を起動したとき、元の呼び出し元が切断されていても、ループは凍結された正確なステップから再開して完了します。同じリクエストをゲートウェイ経由で送信すると（`curl -s 'localhost:8081/actors/swarm-03/work?steps=60'`）、処理中のリクエストがアイドルタイマーを一時停止するため `200` を返します。この呼び出しは 18 秒ではなく約 30 秒かかります。これは `swarm-03` を起動した際に先ほどの凍結されたジョブも再開され、両方のジョブが 1 つの CPU を共有するためです。両方が完了するのを確認するには、1 つのコマンドで `swarm-03` を起動してログを読み取ります（ログは実行中の Actor からのみストリーミングされ、その 3 秒後に再びサスペンドします）。
   ```bash
   curl -s -o /dev/null localhost:8081/actors/swarm-03/state; kubectl ate logs actor swarm-03 -a workshop | grep 'work done'
   ```
   Actor が HTTP リクエストの寿命を超えて続く処理（バックグラウンドジョブやキューコンシューマなど）を実行する場合、Actor はアイドルサスペンドを管理するコンポーネントに自身のアクティビティを報告する必要があります。ゲートウェイのトラッカーはこの目的のために `Touch` メソッドを提供しています。

> **注: クローンは初期状態を共有します。** Substrate はすべてのスウォーム Actor を同じゴールデンスナップショットから復元するため、スナップショット取得*前*に計算された値はすべての Actor で同一になります。
> ```bash
> for a in swarm-03 swarm-04; do curl -s localhost:8081/actors/$a/state | jq -r .bootID; done
> ```
> 両方の Actor が同じ `bootID` を返します。エージェントが起動時に ID を生成したり、乱数生成器をシードしたり、認証情報を取得したりする場合は、プロセス起動時ではなく最初のリクエスト時（または復元後）にそれらの処理を行ってください。
>
> ウォールクロック時刻（壁時計時刻）の扱いにも注意してください。Actor がレジュームされるとサンドボックスの時計が前にジャンプします。サスペンドをまたいで計測された経過時間にはサスペンドされていた時間も含まれ、復元直後に実行されるタイミングループは時計が追いつく間に予期しない結果を生むことがあります。操作の途中でサスペンドが発生し得る場合は、ウォールクロック時刻ではなく完了した作業量でカウントしてください。

### 何が起きたのか
- **高密度集積**はアイドル状態の Actor をサスペンドすることから生まれます。同時に起きている Actor が最大 2 つであるため、20 個の Actor が 2 台のワーカーに収まります。各ワーカーには Actor 間で共有する `cpu: 1` の制限があり、各 Actor は `cpu: 1`（`cpuMillicores: 1000`）を要求します。Substrate のワーカーは複数の Actor を同時にホストできるため、ワーカーの CPU 制限を増やす（または各 Actor の CPU 要求を減らす）ことで、より多くのアクティブな Actor を各ワーカーに詰め込むことができます。
- **リクエストパーキング**はトラフィックバーストを吸収します。受信リクエストは、ターゲットの Actor がワーカーを取得するまで、ルーターのタイムアウト予算の上限まで待機します。
- **アイドル検知はアプリケーションの責務です。** 何が「アイドル」を意味するかを知っているのはあなたのアプリケーションだけだからです。すべてのトラフィックを観測するゲートウェイやフロントドアは、それを実装する自然な場所です。本番システムでは `WorkerPool` 自体もオートスケールします（オプションラボ G を参照）。
- **早めにサスペンドする。** このクラスタ構成では、スナップショットは約 1 MB（P95 は約 4 MB）です。サスペンドには約 0.4 秒、復元には約 0.25 秒かかります。スナップショットあたりの 5 回の Cloud Storage 書き込みコストは約 $0.000025 であるのに対し、`c3-standard-4` ワーカーのコストは 1 秒あたり約 $0.00006 です。数秒以上アイドル状態が続く Actor はサスペンドした方が安価であり、このワークショップで `IDLE_AFTER` を `3s` に設定しているのはそのためです。主なトレードオフは、次のリクエストが復元を待つ頻度をどの程度許容するかです。
- **アイドルとは「追跡対象の処理が実行されていないこと」を意味します。** Actor をサスペンドすると、ゲートウェイをバイパスしたバックグラウンド処理（ステップ 7）も含め、サンドボックス内のすべてが凍結されます。

### チェックポイント
```bash
make verify MODULE=5
```
**行き詰まったら:** `make catch-up MODULE=6` を実行してください。

## フリートのオブザーバビリティ
Duration: 12:00

このセクションのゴールは、「自分のフリートは今何をしているのか？」という問いに、ライブの PromQL クエリ、Google Cloud コンソールのダッシュボード、および Actor ごとのログという 3 つの方法で答えられるようにすることです。Substrate 組み込みのテレメトリとアプリケーション自身のメトリクスの両方を使用します。

![オブザーバビリティのフロー](img/06-observe.svg)

2 つのメトリクスソースが単一のストアに流れ込みます。
- **Substrate** は GKE のマネージドコレクター経由で OpenTelemetry メトリクスをエクスポートします。メトリクス名にドットが含まれているため（例: `ate.workerpool.workers`）、PromQL クエリでは中括弧と引用符で囲みます: `{"ate.workerpool.workers"}`。
- **あなたのゲートウェイ**は `/metrics` で Prometheus メトリクスを公開しています。`PodMonitoring` リソースが Google Cloud Managed Service for Prometheus にそのエンドポイントをスクレイプするよう指示します。

どちらのソースも Cloud Monitoring に書き込まれるため、PromQL を使用して一緒にクエリできます。

### 手順

1. **ゲートウェイをスクレイプし、Prometheus UI を起動する。**
   ```bash
   cat observability/podmonitoring.yaml
   make observe
   make prometheus-ui          # opens http://localhost:9090 (in Cloud Shell: Web Preview > Change port > 9090)
   ```
2. **トラフィックを生成する。** 2 つ目のターミナル（新しいタブが `$HOME` で開く場合は、先にワークショップのチェックアウトディレクトリに `cd` してください）で、スウォーム全体にバースト的なチャットトラフィックを 3 分間送信します。
   ```bash
   source scripts/env.sh     # in the new terminal, from agent-substrate-workshop/intro: puts bin/ (kubectl ate) on PATH
   make load
   ```
3. **Prometheus UI でクエリを実行する**（`http://localhost:9090` → **Graph**、または Cloud Shell のウェブプレビュー `:9090`）。その他のクエリは [observability/queries.md](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/intro/observability/queries.md) にあります。以下の各クエリをコピーして実行してください（`workshop.env` の `CLUSTER_NAME` が `ate-cluster` でない場合は、一致するように `cluster="ate-cluster"` を置き換えてください）。
   - **ビジー状態とアイドル状態のワーカーはそれぞれ何台あるか？** `max by ("ate.worker.state") ({"ate.workerpool.workers", "ate.workerpool.name"="agents", cluster="ate-cluster"})`
     （各 `ateapi` レプリカがプール全体を報告するため、`sum` ではなく `max` を使用します。）この状態は CPU 使用率ではなく Actor スロット（デフォルト `1000` のうちの `1`）をカウントしているため、ビジー状態のワーカーは `at_capacity` ではなく `partial` として表示されます。
   - **ルーターはサスペンドされた Actor をどれくらいの頻度でレジュームしたか？** `sum by ("ate.router.resume") (rate({"atenet.router.route.duration_count", top_level_controller_name="atenet-router", cluster="ate-cluster"}[2m]))`
   - **レジュームにはどのくらい時間がかかっているか？** `histogram_quantile(0.95, sum by (le, "ate.actor.operation.name") (rate({"ate.actor.lifecycle.operation.duration_bucket", cluster="ate-cluster"}[5m])))`
   - **チャットターンの結果とアクティブな Actor 数はどうなっているか？** `sum by (outcome) (rate(workshop_chat_turns_total{cluster="ate-cluster"}[2m]))`
     および `max(workshop_actors_awake{cluster="ate-cluster"})`

   データポイントは、それを生成したトラフィックの **1〜3 分後**に表示されます。チャートが空の場合は、1 分待ってからクエリを再実行してください。
4. **Google Cloud コンソールでダッシュボードを表示する。** `https://console.cloud.google.com/monitoring/dashboards?project=$PROJECT_ID` を開きます。
   - **Agent Substrate Workshop**（あなたのダッシュボード）: フリートの状態、Actor ライフサイクル、ルーターリクエスト、スナップショット、およびゲートウェイメトリクスを 1 ページに表示します。
   - Substrate の **gRPC**、**E2E latency**、および **Snapshot** ダッシュボード: プラットフォームメンテナー向けの運用ビューを提供します。

   `make load` の実行中に、アクティブな Actor 数がワーカー容量に追従し、レジュームされたリクエストが増え、各トラフィックバーストの後にアイドルサスペンドが発生する様子を観察してください。
5. **単一の Actor をワーカー間で追跡する。** Actor は単一の Pod に紐づいていないため、そのログも単一の Pod には紐づいていません。ステップ 5 と 6 では、`buddy` を起動して再びサスペンドさせ、実行されていたワーカー Pod を削除することで、次のレジュームが別の Pod で行われるようにします。まず、`make load` がまだ実行中であれば停止してください。1 つ目のターミナルで `buddy` のログをストリーミングします。
   ```bash
   kubectl ate logs actor buddy -a workshop -f
   ```
   2 つ目のターミナルで `buddy` をレジュームし、そのワーカー Pod 名を記録します。
   ```bash
   source scripts/env.sh     # if this is a fresh terminal, from agent-substrate-workshop/intro: puts bin/ (kubectl ate) on PATH
   kubectl ate resume actor buddy -a workshop
   FIRST=$(kubectl ate get actor buddy -a workshop -o json | jq -r .status.workerAssignment.workerPod)
   echo "$FIRST"
   ```
   ゲートウェイは約 3 秒後にアイドル状態の Actor をサスペンドします。約 10 秒待ってから、そのワーカー上で実行中の Actor が存在しないことを確認してください。`buddy` は `ACTOR_STATE_SUSPENDED` を示し、その Pod のワーカーエントリは `0/1000` Actor を示しているはずです。
   ```bash
   kubectl ate get actors -a workshop
   kubectl ate get workers -n workshop
   ```
6. **`buddy` を新しいワーカーに移動し、レジュームをトレースする。** ワーカー Pod を削除すると、その上で実行中のすべての Actor が終了してしまうため、ステップ 5 でそのワーカーの Actor が `0/1000` であることを確認できた場合のみ次に進んでください。2 つ目のターミナルでワーカー Pod を削除し、トレースを有効にして `buddy` をレジュームします。
   ```bash
   kubectl -n workshop delete pod "$FIRST"
   kubectl ate --trace resume actor buddy -a workshop     # prints: Tracing enabled. Trace ID: <id>
   ```
   Deployment が削除された Pod を置き換え、`buddy` は別のワーカー Pod 上で起動します。
   ログストリームには `Actor is currently running on pod …` が 2 つの異なる Pod 名で 2 回出力され、そのままストリーミングが続きます。
   `Actor restoring` および `Actor restored` のログエントリには、CLI が出力したトレース ID と一致する `trace_id` フィールドが含まれています。

7. **ログエクスプローラで Actor の履歴を表示する。** `kubectl ate logs` は現在その Actor をホストしている Pod からのログのみをストリーミングします。Pod をまたいだ完全な履歴を表示するには、Google Cloud コンソールでログエクスプローラを開き、次のクエリを実行してください（`CLUSTER_NAME` が異なる場合は `ate-cluster` を置き換えてください）。
   ```
   resource.type="k8s_container"
   resource.labels.cluster_name="ate-cluster"
   (labels."ate.actor.name"="buddy" OR jsonPayload."ate.actor.name"="buddy")
   ```
   このクエリは、3 つのコンポーネントと 2 つのワーカーをまたぐ単一のタイムライン（`ateworker` の `Actor restoring`、`atelet` の `Restore timing breakdown`、`ateapi` の `Actor state changed`（`resuming`、`running`、`suspended`）、およびエージェント自身のログ行）を返します。`OR` フィルタの両方の条件を含めてください。`ateapi` と `atelet` は Actor ID を `labels` ではなく `jsonPayload` に書き込むため、`labels` のみでフィルタすると状態遷移を見逃してしまいます。

8. **トレース ID で 1 つのリクエストを追跡する。** ログエクスプローラで、ステップ 6 の `--trace` resume コマンドで取得したトレース ID を使って、フィルタを `jsonPayload.trace_id="YOUR_TRACE_ID"` に置き換えます。このクエリは、`ateapi`、`atelet`、`ateworker` をまたぐその単一のリクエストを抽出します。同じ ID を **Cloud Trace** → **Trace Explorer** に貼り付けると、リクエストをスパンのウォーターフォールとして検査できます。

### 何が起きたのか
- Substrate のテレメトリは**プラットフォーム**（ワーカー、ライフサイクル操作、ルーティング、スナップショット）を記述します。ゲートウェイのメトリクスは**アプリケーション**（チャットターン、モデルレイテンシ、トークン使用量、アイドルポリシー）を記述します。フリートの運用にはその両方が必要です。
- すべてのダッシュボードウィジェットは `observability/dashboard.json` で定義された PromQL クエリを使用しており、アラートポリシーでも再利用できます。
- `make dashboards` はべき等です。JSON ファイルを編集してコマンドを再実行すると、ダッシュボードが更新されます。
- **Managed Prometheus は Actor を直接スクレイプしません。** Actor はサンドボックス内で共通の汎用ホスト名と IP アドレスを共有しているため、Actor から OTLP メトリクスを直接プッシュするには OpenTelemetry コレクター用の `http` `EgressPolicy` ルールが必要になります（`docs/observability.md`）。代わりに、このセクションのアプリケーションレベルのメトリクスはすべて常時稼働のゲートウェイから取得し、Actor ごとの詳細は Cloud Logging（ステップ 7）に集約しています。
- メトリクスは Actor ごとに別々の時系列が作成されるのを避けるため Actor ID を省略しています。ログとトレースには Actor ID が含まれており、`trace_id` がそれらを相互に結びつけます。CLI が ID を出力し、そのリクエストに対するすべての Substrate ログエントリにその ID が含まれ、Cloud Trace がエンドツーエンドのスパンを可視化します。

### チェックポイント
```bash
make verify MODULE=6
```
**行き詰まったら:** `make catch-up MODULE=7` を実行してください。

## まとめ
Duration: 03:00

このセクションのゴールは、これまで使用したプリミティブが実世界のエージェントシステムにどう対応づくかを振り返り、プラットフォームの現在の制限事項を確認し、クリーンアップまたはオプションラボへの進み方を案内することです。

### 構築したもの

| 構築したもの | Substrate プリミティブ | 実運用システムでの使われ方 |
|---|---|---|
| `WorkerPool` `agents` | 事前に起動された汎用キャパシティ | すべてのデプロイメント |
| テンプレート `agent-v1` → `agent-v3` | 不変なテンプレートとゴールデンスナップショット | **google/ax (`Task`)**: イメージと環境変数を `TASK-tmpl-HASH` にハッシュ化 |
| `hello`、`memo` | サスペンド/レジューム、`MEMORY` と `VOLUMES` の忠実度 | **google/ax (`Workspace`)**: `VOLUMES` 忠実度を持つ `/workspace` `durableDir` |
| ゲートウェイ `/v1/model` | プレゼンスとコグニションの分離 | **always-on-agent**: プレゼンスサービスとサスペンド可能なコグニション Actor |
| ゲートウェイ限定の `EgressPolicy` | デフォルト拒否のエグレス | **agent-substrate/env**: LLM ツール用のサンドボックス化シェル |
| `swarm-01…20` とアイドルサスペンド | 高密度集積とリクエストパーキング | **agent-swarm**: オートスケールする 2〜5 台のワーカー上で 50 個のエージェント（ワーカーあたり 4 個） |
| ダッシュボードとログ | OpenTelemetry と Managed Service for Prometheus | 上記のあらゆるシステムの運用 |
| `buddy` が名前を記憶する | Actor ごとの永続状態 | **hermes**: 永続的なアイデンティティを持つエージェント |

**1 つ上のレイヤーへ:** [`agent-substrate/env`](https://github.com/agent-substrate/env) と [`google/ax`](https://github.com/google/ax)。
「Hello Actor」から「高密度集積とアイドル管理」まで、各 Substrate プリミティブがどのように機能するかを確認するために、テンプレート、`/data` 永続化、Readiness Probe、ルーティングヘッダー、モデルアクセスを手作業で設定しました。より高レベルのツールは、これらのパターンをパッケージ化して提供します。
`agent-substrate/env`（[オプションラボ A](#9)）はサンドボックス化されたシェルとファイル API を組み込み MCP サーバー付きの Actor にラップし、**AX**（[オプションラボ B](#9)）は `env` のゲスト gRPC サービス（`ax ssh`）を宣言的な `Task`、`Workspace`、`Model` コントロールプレーン（`ax apply -f`）の内部に組み込んでいます。

比較として、**agent-sandbox**（`kubernetes-sigs/agent-sandbox`）はエージェントセッションごとに 1 つの Pod を実行することで、Substrate 統合なしに同様のユースケースに対応します。その `SandboxTemplate` は `ActorTemplate` に、`SandboxWarmPool` は `WorkerPool` に対応しており、どちらのプロジェクトもサスペンドとレジュームが可能です。違いは、多数の Actor が少数の汎用ワーカーを共有し、サスペンドされた Actor がメモリとディスクのスナップショットからそのうちの任意のワーカー上にレジュームされる点です。完全な比較表については「アーキテクチャツアー」セクションを参照してください。

### 構築前に知っておくべき制限事項
- **atespace 内の認可はロールベース（`AccessPolicy`）です。** atespace に対して `editor` または `admin` が付与されたすべてのプリンシパルは、その atespace 内のすべての Actor を操作できます（Actor 単位の ACL はありません）。
- **`--token-file` を指定しない場合、`kubectl ate` は共有の `ate-client` ID として動作します。** インストーラはこれをグローバルオーナーに設定しています。
  Substrate の認可ガイドでは、開発用途以外でこの設定を維持しないよう推奨しています。共有インストール環境では、各自が自分自身として操作できるよう `--token-file` を渡してください。
- **`CRASHED` 状態の Actor には介入が必要です**（人間またはコントローラによる対応）: `resume` はクラッシュした Actor を拒否するため、レジュームする前に `kubectl ate revert actor X -a Y` を実行して最後のスナップショットの `SUSPENDED` 状態にロールバックするか、`kubectl ate delete actor X -a Y` で削除してください。
- **アイドル検知はアプリケーションの責務です**（「高密度集積とアイドル管理」を参照）。`WorkerPool` のサイジングも同様です（オプションラボ G を参照）。
- Substrate は現在 IPv4 のみをサポートしており、GPU はサポートせず、gVisor 下では Actor ごとに 1 つの `durableDir` をサポートしています。
- **Managed Prometheus は Actor を直接スクレイプしません。** Actor はサンドボックス内で共通の汎用ホスト名と IP アドレスを共有しているため、Prometheus のスクレイピングは常時稼働ティアで実行するか（「フリートのオブザーバビリティ」を参照）、Actor が `http` `EgressPolicy` ルール経由でコレクターに OTLP メトリクスをプッシュします（`docs/observability.md`）。Actor ごとの詳細はログに記録されます。
- テンプレートの環境変数はリテラル値であり、スナップショットに保存されます。シークレットはゲートウェイに保持するか、エグレス認証情報インジェクションを使用してください（オプションラボ J を参照）。
- Substrate は急速に進化しています。`SUBSTRATE_REF` を固定し、コントロールプレーンと合わせてワーカーイメージを再ビルドしてください。

### さらに進む: オプションラボ

オプションラボは、クラスタへの変更の大きさが小さい順に並んでいます。後のラボが前のラボに影響を与えないよう、順番に進めてください。
- **ラボ A〜E** は独自のネームスペースと Actor の範囲内に留まります。
- **ラボ F〜H** および **J** は共有のクラスタ全体のリソースを変更するため、次に進む前に各ラボのクリーンアップ手順を実行してください。
- **ラボ I** はネストされた仮想化（nested-virtualization）ノードプールとクラスタ全体の `SandboxConfig` を追加します。

| ラボ | 内容 | クラスタへの影響 |
|---|---|---|
| **[A — `agent-substrate/env` によるエージェント環境](#9)**（ここから開始） | クラスタに `ate-env` をインストールし、CLI と MCP 経由でサンドボックス化されたシェルを操作します。 | `ate-env` ネームスペース、atespace、および `WorkerPool` を追加 |
| **[B — `google/ax` による宣言的なタスクとワークスペース](#9)** | AX コントロールプレーン（`ax-server`）をデプロイし、`Workspace` と `Task` マニフェストを適用して、作成される Substrate レコードを検査し、`ax ssh` でシェルを開きます。 | `ax-system` ネームスペース、`ax-workshop` atespace、および `ax-workers` `WorkerPool` を追加 |
| [C — 何がアイドルと見なされるか？](#9) | ビジーな Actor を起き続けさせるハートビートを使って、バックグラウンド処理とアイドルサスペンドを連携させます。 | あなたのエージェントを使用し、新しいテンプレートを 1 つ追加 |
| [D — タグ、クローン、リバート](#9) | Actor のスナップショットにタグを付け、新しい Actor にクローンし、状態をリバートします。 | あなたの Actor を使用し、アイドルサスペンドのオン・オフを切り替え |
| [E — 独自の gRPC クライアント](#9) | Go から `ateapi` を直接呼び出します。 | あなたの Actor を使用 |
| [F — オブザーバビリティ深掘り](#9) | アラート、SLO、トレーシング、および Actor ごとのドリルダウンダッシュボードを設定します。 | プロジェクトのアラートポリシーを作成し、2 台のワーカー上で意図的に Actor をクラッシュさせ、プールを飽和させる |
| [G — WorkerPool のオートスケール](#9) | ワーカー需要に基づく HorizontalPodAutoscaler を設定します。 | クラスタの `external.metrics.k8s.io` API を専有するため、ラボ H の前にクリーンアップが必要 |
| [H — 50:20 の agent-swarm](#9) | リファレンスのマルチエージェントデモをデプロイします。 | `external.metrics.k8s.io` API を専有し、ルーターフラグにパッチを適用し、約 11.5 GiB のメモリを要求するため、完了後にクリーンアップが必要 |
| [I — microVM サンドボックスクラス](#9) | gVisor の代わりにハードウェア仮想化された microVM 分離で Actor を実行します。 | taint 付きのネストされた仮想化ノードプールとクラスタ全体の `SandboxConfig` を追加（追加のノードコストが発生） |
| [J — エグレス認証情報インジェクション](#9) | Actor に認証情報を公開せずにエグレスプロキシが認証情報を注入できるよう `ate-secret://` ルールを使用します。 | `workshop-secrets` ネームスペースを追加し、`k8s-credential-provider-namespace-policy` で `workshop` のアクセスを許可 |

### クリーンアップ
このワークショップ専用に作成したプロジェクトであれば、プロジェクトごと削除するのが最も簡単で完全なクリーンアップ方法です。そうでない場合は以下を実行してください。
```bash
make teardown          # deletes workshop resources; keeps the cluster, bucket, and Artifact Registry repository
YES=1 scripts/teardown.sh --all   # also deletes the bucket, Artifact Registry repository, IAM bindings, and snapshot transfer service account
make delete-cluster    # deletes the cluster's PersistentVolumeClaims (and their disks) first, then deletes the cluster
```
インストラクター主導のイベントでは、インストラクターがプロビジョニングしたクラスタを削除する前に確認してください。

## 付録: オプションコンテンツ

### オプションラボ A — `agent-substrate/env` によるエージェント環境 (30–45 min)

> **クラスタへの影響:** Namespace スコープ。ワークショップの隣に `ate-env` ネームスペース、atespace、WorkerPool を追加します。`workshop` 内のリソースは一切変更されません。

[`agent-substrate/env`](https://github.com/agent-substrate/env) は、Substrate Actor 内で動作する**サンドボックス化されたシェル環境**を LLM（またはあなた自身）に提供します。環境を作成し、コマンドを実行し、ファイルの読み書きを行い、スリープさせることができます。復帰時にはファイルがそのまま保持されています（自分のクラスタで確認してください — ステップ 2 の注記を参照）。CLI、Go クライアント、Python クライアント、および組み込みの **MCP** サーバーを公開しています。

これはモジュール 4〜5 で構築したパターン（サスペンド可能な Actor の前段に常時稼働 API を配置する構成）を製品化したものです。

> **env はアルファ版かつ v1 未満です。** `env` のタグ付きリリース（最新: `v0.0.10`）には、私たちの Substrate ビルドに近いバージョンを固定しているものがありません。そのため、このラボでは `main` ブランチの特定コミットに `env` を固定しています。選択前に実施した互換性チェックについては、以下の「どの env コミットを使うか、およびその理由」を参照してください。

#### どの env コミットを使うか、およびその理由

このワークショップの `SUBSTRATE_REF` は `v1.0.0` です（`app/go.mod` に `go.ate.dev/substrate v1.0.0` として固定）。

`env` のすべてのタグと `main` を確認した結果は次のとおりです:

| env ref | substrate 固定バージョン (`go.mod`) | `v1.0.0` との互換性 |
|---|---|---|
| `v0.0.7`–`v0.0.10` | `v0.0.0-20260717234919-a2d55e99e02e` (2026-07-17) | `v0.2.0` より前（`readyz`、`snapshotsConfig`） |
| `2c780cd` | `go.ate.dev/substrate v0.5.1-0.20261018212731-ddb46651d605` (2026-10-18) | [`patch-env-v060.py`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/intro/optional/A-env/patch-env-v060.py) を適用することで `v1.0.0` に一致（`ServiceAccount/ate-env-api`、`ate-env manifest access-policy`、`sandboxConfig` なしの `workerSelector`、`ate.dev/v1` `WorkerPool`、`go.ate.dev/substrate/api/ateapi/v1`、クラスタデフォルトのスナップショット保存先、および整数の `cpuMillicores`/`memoryBytes` 制限） |

このラボでは `env` を次のコミットに固定します:

```
ENV_REF=2c780cd94891c134cd10375a30a5e1e662ee2c2d   # env, 2026-10-18
```

小さなべき等パッチスクリプト（[`patch-env-v060.py`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/intro/optional/A-env/patch-env-v060.py)）により、`ateapi`/`v1` のインポート、`ResourceRequirements`、`SnapshotConfig` が更新され、`go.ate.dev/substrate` が `v1.0.0` に引き上げられます。

#### 始める前に知っておくべき 2 つのこと

- **ゲストイメージにはほとんど何も含まれていません。** `ate-env-guest` のコンテナベースは公式の `bash` イメージ（Alpine + `bash`、env の `.ko.yaml` で指定）です。ベースイメージを自分で変更しない限り、`curl`、`python3`、`pip` は含まれていません。以下のステップ 3 で実際に含まれているものを確認し、egress チェックには `curl` の代わりに `wget`（Alpine の busybox の一部）を使用します。後から Python 対応のベースイメージを追加する場合に備えて、`pip`/PyPI へのアクセスを制限しておくことには依然として価値があります（ステップ 5 でポリシーを設定する理由はここにあります）。
- **`/work` ディレクトリは存在しません。** ゲストのファイルシステムとプロセスルートのデフォルトは `/` です（env 自身のクイックスタートでも `/note.txt` のようなパスに書き込みます）。そのため、このラボでも同様にします。自分で作成しない限り、スクラッチディレクトリが存在すると仮定しないでください。

#### 1. ビルドとインストール（すべてのイメージを自分でビルド）

```bash
source scripts/env.sh   # workshop.env into this shell (bash or zsh): KO_DOCKER_REPO, BUCKET_NAME, REPO_ROOT, …
ENV_REF=2c780cd94891c134cd10375a30a5e1e662ee2c2d
git clone https://github.com/agent-substrate/env .workshop/env 2>/dev/null; git -C .workshop/env fetch origin "$ENV_REF" && git -C .workshop/env checkout "$ENV_REF"
cd .workshop/env
python3 "$REPO_ROOT/optional/A-env/patch-env-v060.py" .
go build ./... && go test ./cmd/ate-env/
export KO_DOCKER_REPO
API_IMAGE=$(ko build --base-import-paths ./cmd/ate-env-api)
GUEST_IMAGE=$(ko build --base-import-paths ./cmd/ate-env-guest)
go build -o "$REPO_ROOT/bin/ate-env" ./cmd/ate-env
cd "$REPO_ROOT"

# --replicas 2 matches this workshop's WorkerPool size (module 2); env's own default is 5.
# Pre-create the ate-env atespace and grant ate-env-api's ServiceAccount editor on it (v0.6.0+ enforces
# OpenFGA authorization by default):
kubectl ate create atespace ate-env 2>/dev/null || true
ate-env manifest access-policy | kubectl ate create access-policy -a ate-env -f - 2>/dev/null || true
ate-env manifest --api-image "$API_IMAGE" --worker-image "$(cat .workshop/worker-image)" --replicas 2 \
  | kubectl apply -f -
kubectl -n ate-env rollout status deploy/ate-env-api
ate-env manifest template --guest-image "$GUEST_IMAGE" --snapshots-bucket "gs://$BUCKET_NAME/ate-env/" --cpu 1 --memory 512Mi \
  | kubectl ate create actor-template -f -
kubectl ate get atespaces                                      # "ate-env" is listed next to "workshop"
kubectl ate get actor-template default-template -a ate-env     # repeat until GOLDEN TAG is set (~20s)
```

これにより、Kubernetes namespace `ate-env`（`ate.dev/api-access: "true"` ラベル付き）が作成され、専用の WorkerPool（`default-template-workerpool`、2 ワーカー。Pod の CPU やメモリ制限を設定しないため、モジュール 5 の 1-CPU ワーカーとは異なり `kubectl ate get workers -n ate-env` では各ワーカーがノード全体を提供しているように表示されます）と、ゲートウェイの役割を果たす `ate-env-api` Deployment（サスペンド可能な環境 Actor へプロキシする唯一の常時稼働コンポーネント）がデプロイされます。`ate-env` 自体はプレーンな Go バイナリであり、イメージのビルドもクラスタアクセスも不要で、API サービスへのアドレスだけで動作します。

#### 2. 環境を使用する

```bash
scripts/forward.sh ate-env-api ate-env svc/ate-env-api 7777 7777   # background port-forward; `make stop-forwards` stops it
ate-env create dev1
ate-env dev1 shell 'uname -a; echo hello > /note.txt; ls -la /note.txt'
echo "print('hi from the sandbox')" | ate-env dev1 write /hi.py
ate-env dev1 read /hi.py
ate-env suspend dev1
kubectl ate get actors -a ate-env            # dev1 SUSPENDED
ate-env dev1 shell 'cat /note.txt'       # auto-resumes; verify the file is still there
```

> **自分のクラスタで確認:** env の `ActorTemplate`（上記の `manifest template` で作成）は `snapshotConfig.preferredFidelity: SNAPSHOT_FIDELITY_MEMORY` を設定しているため、明示的な `durableDir` ボリュームがなくても `/note.txt`（rootfs オーバーレイ内）とメモリ上の状態がサスペンドをまたいで保持されます（モジュール 3 の `SNAPSHOT_FIDELITY_MEMORY` と `SNAPSHOT_FIDELITY_VOLUMES` の比較を参照）。

#### 3. 多重化（マルチプレキシング）

```bash
for i in $(seq 1 10); do ate-env create env$i; ate-env env$i shell "echo env$i > /id"; ate-env suspend env$i; done
kubectl ate get actors -a ate-env
ate-env env7 shell 'cat /id'
```

10 個の環境を 2 つのワーカーで実行しています — モジュール 5 のスウォームと同じ高密度集積の仕組みです。

そのうちのいくつかがまだレジュームしている間に、ゲストイメージ内に実際に何があるか確認しましょう:

```bash
ate-env dev1 shell 'which curl python3 pip wget sh; cat /etc/os-release | head -2'
```

「始める前に知っておくべき 2 つのこと」で説明したとおり、`curl`、`python3`、`pip` は空で返り、`wget` と `sh` が見つかるはずです。

#### 4. MCP 経由で操作する

API は `POST /v1alpha/envs/{id}/mcp` で組み込み MCP サーバーを公開しており、`read_file`、`write_file`、`shell` のツールを提供します（`ENV_REF` 時点の `internal/mcp/tools.go`。env のトップレベル README には `edit_file`、`glob`、`grep` も記載されていますが、このコミットでは登録されていません）。トランスポートには MCP の **Streamable HTTP** を使用するため、単純な JSON 応答であっても、生成可能な両方のレスポンス形式を指定する `Accept` ヘッダーが必要です:

```bash
curl -s -X POST localhost:7777/v1alpha/envs/dev1/mcp \
  -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}' | jq '.result.tools[].name'
curl -s -X POST localhost:7777/v1alpha/envs/dev1/mcp \
  -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"shell","arguments":{"command":"cat /note.txt"}}}' | jq
```

任意の MCP クライアントをその URL（`http://localhost:7777/v1alpha/envs/dev1/mcp`）に向けるだけで、LLM は永続的でサンドボックス化された、サスペンド可能なシェルとファイルツールを利用できるようになります。

#### 5. egress をロックダウンする（env はポリシーを設定しない）

ワークショップで学んだとおり、EgressPolicy を持たない Actor にはアウトバウンドネットワークが一切許可されません。実際のコーディングエージェント用サンドボックスをロックダウンするように、PyPI だけへのアクセスを許可してみましょう:

```bash
source scripts/ate-api.sh
egressctl -a ate-env apply -f optional/A-env/egress-pypi.yaml --all
ate-env suspend dev1
ate-env dev1 shell '
  wget -q --no-check-certificate -T 5 -O /dev/null https://pypi.org/simple/ && echo "pypi: reachable" || echo "pypi: FAILED (check the policy)"
  wget -q --no-check-certificate -T 5 -O /dev/null https://example.com 2>/dev/null && echo "example.com: reachable (should not happen)" || echo "example.com: denied"
'
```

ここでは「始める前に知っておくべき 2 つのこと」で述べた理由により、`curl` の代わりに `wget` を使用しています。なぜ `--no-check-certificate` が必要なのでしょうか? `https` ホスト名ルールでは、egress ゲートウェイが TLS を終端し、`pypi.org` 用に発行した証明書（ゲートウェイの MITM CA `egress-mitm.ate.dev` にチェーンする証明書）を提示するためです。env テンプレートはその CA をマウントしていないため（[ラボ J](#9) のステップ 5 で `systemInfo` trust-bundle ボリュームを使ったマウント方法を紹介しています）、検証を行うクライアントは `certificate verify failed` で停止します。
いずれにせよ、ここで重要なのは 2 行の対比です。`pypi.org` はゲートウェイを通過し、`example.com` は拒否されます。

#### 6. ダッシュボードで確認する

モジュール 6 と同じシグナルを、`workshop` ではなく `ate-env` atespace でフィルタリングして確認します:

```bash
make prometheus-ui   # http://localhost:9090
```

Prometheus UI（または Cloud Console → Monitoring → Metrics Explorer → PromQL）に貼り付けてください:

| 確認項目 | PromQL |
|---|---|
| フリート: env のプール上のワーカー状態 | `max by ("ate.worker.state") ({"ate.workerpool.workers", "ate.workerpool.name"="default-template-workerpool", cluster="ate-cluster"})` |
| 多重化: 約 10 個の環境で 2 つ以上のワーカーが必要になったか? | `{"ate.workerpool.desired_workers", "ate.workerpool.name"="default-template-workerpool", cluster="ate-cluster"}` vs `{"ate.workerpool.ready_workers", "ate.workerpool.name"="default-template-workerpool", cluster="ate-cluster"}` |
| envN のサスペンド/レジューム遅延 | `histogram_quantile(0.95, sum by (le, "ate.actor.operation.name") (rate({"ate.actor.lifecycle.operation.duration_bucket", cluster="ate-cluster"}[5m])))` |
| `ate-env envN shell` はレジュームをトリガーしたか、それともウォーム状態の Actor に接続したか? | `sum by ("ate.router.resume") (rate({"atenet.router.route.duration_count", top_level_controller_name="atenet-router", cluster="ate-cluster"}[5m]))` |

Cloud Console → Logging → Logs Explorer でも、モジュール 6 と同じ Actor ごとのビューが使えます。atespace を入れ替えるだけです（ateapi は `labels` ではなく `jsonPayload` に書き込みます）:
```
resource.type="k8s_container"
resource.labels.cluster_name="ate-cluster"
resource.labels.namespace_name="ate-system"
"Actor state changed"
jsonPayload."ate.atespace"="ate-env"
```
すでに構築したフリートの隣で、`dev1`/`env1`…`env10` フリート全体がサスペンドとレジュームを繰り返す様子が確認できます。
ワークショップ独自の Cloud Monitoring ダッシュボード（`observability/dashboard.json`、モジュール 0 で適用）と Substrate の 3 つのダッシュボード（`make dashboards` で適用）は `workshop` atespace と `agents` WorkerPool に固定されているため、`ate-env` のトラフィックを直接表示することはできません。この atespace については、モジュール 6 で Prometheus UI を使ったのと同じように上記のアドホッククエリを使用してください（`workshop.env` の `CLUSTER_NAME` が `ate-cluster` でない場合は、上記クエリの `ate-cluster` を置き換えてください）。

#### コードを読む

- `cmd/ate-env/manifest.go`: env が namespace、WorkerPool、`ServiceAccount/ate-env-api`、API Deployment/Service をどのように生成するか、また個別の `manifest access-policy` と `manifest template` サブコマンドについて確認できます。モジュール 2 で自分で作成したマニフェストと比較してください — `buildWorkerPool` は WorkerPool に `ate-env/workerpool: default-template-workerpool` というラベルを付け、`buildActorTemplate` は一致する `workerSelector` を設定して、env の Actor がワークショップの `agents` プールではなく `default-template-workerpool` 上で実行されるようにしています。
- `internal/ate/client.go`: 2 つ目の本番向け ateapi クライアント実装です — TLS、呼び出しごとに再読み込みするベアラー トークンファイル、およびあなたのゲートウェイと同じ `ate-target-actor` ルーターヘッダーを使用しています。その `fileTokenCreds` を `app/internal/ateclient` の `fileToken` と比較してみてください。同じアイデアを独立して実装したものです。

#### クリーンアップ

```bash
for e in dev1 $(seq -f 'env%g' 1 10); do ate-env delete "$e"; done
kubectl ate delete actor-template default-template -a ate-env
kubectl ate delete atespace ate-env
ate-env manifest --api-image x --worker-image x | kubectl delete -f - --ignore-not-found
make stop-forwards   # stops step 2's ate-env-api forward (and the workshop's other port-forwards)
```

#### 次へ

続けて[オプションラボ B — `google/ax` による宣言的なタスクとワークスペース](#9)（`ax ssh` を動かすために `ax-task-runner` 内に `env` のゲスト gRPC サーバーを組み込んでいます）に進むか、他のオプションラボについて[モジュール 7 — まとめ](#8)に戻ってください。

### オプションラボ B — `google/ax` による宣言的なタスクとワークスペース (30–45 min)

> **クラスタへの影響:** Namespace スコープ。ワークショップの隣に `ax-system` ネームスペース、`ax-workshop` atespace、および `ax-workers` WorkerPool を追加します。`workshop` 内のリソースは一切変更されません。

[AX (`google/ax`, Agent eXecutor)](https://github.com/google/ax) は、Agent Substrate の上に構築された宣言的オーケストレーター（`ax.io/v1alpha1`）です。[ラボ A (`agent-substrate/env`)](#9) が命令型のサンドボックス化シェルを提供したのに対し、AX はあらゆるエージェントデプロイメントで繰り返し必要になる次の 3 つを `kubectl` スタイルのマニフェストとして提供します:

- **`Workspace`**: Git リポジトリ、シードファイル（`AGENTS.md` など）、MCP サーバー、スキルをあらかじめ組み込み、サンドボックスが最初から環境を整えた状態で起動できるようにします。
- **`Task`**: 1 つ以上の `Workspace`、コンテナイメージ、コマンド、環境変数をバインドし、Substrate の `ActorTemplate` および `Actor` へとリコンサイルします。
- **`Model`**: 各タスクの環境変数に分散させる代わりに、LLM プロバイダ設定と Kubernetes Secret 参照を 1 か所にまとめて管理します。

内部では、AX はこれらのマニフェストをモジュール 2〜5 で手作業により構築したのとまったく同じ Substrate プリミティブにコンパイルし、`ax ssh` を提供するために `agent-substrate/env` のゲスト gRPC サーバーをタスクランナー（`ax-task-runner`）に組み込んでいます。

```mermaid
flowchart LR
  CLI["ax CLI<br/>(apply, watch, ssh,<br/>suspend, resume)"] --> AXS["ax-server<br/>(ax-system)"]
  AXS --> R[(Redis<br/>Tasks, Workspaces,<br/>Models, Locks)]
  AXS -- "EnsureAtespace<br/>EnsureActorTemplate<br/>EnsureActor" --> API["ateapi<br/>(ate-system)"]
  CLI -- "ax ssh (gRPC +<br/>ate-target-actor)" --> RTR["atenet-router"]
  RTR --> W["ax-workers pod<br/>▶ ax-task-runner (PID 1)<br/>+ /workspace durableDir"]
```

#### どの AX コミットを使うか、およびその理由

このワークショップの `SUBSTRATE_REF` は `v1.0.0` です（`app/go.mod` に `go.ate.dev/substrate v1.0.0` として固定）。

アップストリームの `google/ax` は古い Substrate コミット（`go.mod` 内で `v0.0.0-20260918201817-944abe3278b8`）を固定しています。このラボでは AX を次のコミットに固定します:

```
AX_REF=ac2332829f22360ff97b0ba34d94dd0dd782f17e   # google/ax main, 2026-10-12
```

ステップ 1 ではビルド前に [`optional/B-ax/patch-ax-v040.py`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/intro/optional/B-ax/patch-ax-v040.py) を実行して `v1.0.0` に対応させます:

1. **Substrate `v1.0.0` の proto およびモジュールパスの変更**: `github.com/agent-substrate/substrate/pkg/proto/ateapipb` → `go.ate.dev/substrate/api/ateapi/v1`（`v1.0.0`）、`ContainerReadyz` → `WakeupProbe` + `HttpGetAction`（ランナーの HTTP サーバーが起動した直後に Actor が `RUNNING` へ遷移するよう `/healthz` を指定し、その間 `TaskReconciler` が `/readyz?check=workspace` をポーリング）、`SnapshotsConfig`（`OnPause`/`OnResume` 付き）→ `SnapshotConfig`（`PreferredFidelity: SNAPSHOT_FIDELITY_VOLUMES`、クラスタの `--snapshot-location` を使うため `StorageLocation` を省略）、`ActorTemplate` から `SandboxConfig` を削除（サンドボックスクラスは `WorkerPool` が決定）、`ResourceRequirements.Limits`（`CpuMillicores: 1000`, `MemoryBytes: 536870912`）、`WorkerPodIp` → `WorkerPodIps`、`DeleteActorRequest.AnyState` の削除、`CreateAtespace` の前に `GetAtespace` を確認（事前作成された atespace 上の `editor` が `global:root` に対する `can_create_atespace` を必要としないようにするため）、およびテンプレートのゴールデンスナップショット完了待ちの間 `EnsureActor` でリトライ（`FailedPrecondition`）。
2. **`ko` でビルドしたランナーパス**: AX の `.ko.yaml` はすでに `cmd/ax-task-runner` に `alpine/git:latest`（Alpine + `git`、`sh`、`wget`）を使うよう設定されており、`ko build` によって Docker なしで `@sha256:` ダイジェスト固定のランナーイメージを生成できます。パッチは `internal/substrate/client.go` の `DefaultGuestCommand` を `/usr/local/bin/ax-task-runner` から `ko` がバイナリを配置する `/ko-app/ax-task-runner` に切り替えます。
3. **`WorkerSelector`、`VOLUMES` フィデリティ用マーカーパス、および namespace スコープ RBAC**: AX タスクがワークショップの `agents` プールではなく専用の `ax-workers` プール上で実行されるよう `workerSelector: {workload: ax-worker}` を追加し、AX の初回実行マーカーディレクトリ（`internal/workspace/setup.go` の `DefaultAXDir`）を `/ax` から `/workspace/.ax` へ移動して `/workspace` の `durableDir` 内に配置し `SNAPSHOT_FIDELITY_VOLUMES` でのサスペンド/レジューム後も残るようにし（[モジュール 3 パート B](#4)）、`Namespace/ax-system` に `ate.dev/api-access: "true"` ラベルを付与し、デプロイメントが厳密に `ax-system` namespace スコープ内に収まるよう `deploy/ax-server.yaml` からクラスタワイドの Secret 用 `ClusterRole` と `ClusterRoleBinding` を削除します。

#### 1. AX をビルドしてデプロイする（すべてのイメージを自分でビルド）

```bash
source scripts/env.sh   # workshop.env into this shell (bash or zsh): KO_DOCKER_REPO, BUCKET_NAME, REPO_ROOT, …
export PATH="$REPO_ROOT/bin:$PATH"
AX_REF=ac2332829f22360ff97b0ba34d94dd0dd782f17e
git clone https://github.com/google/ax .workshop/ax 2>/dev/null; git -C .workshop/ax checkout -f "$AX_REF"
python3 optional/B-ax/patch-ax-v040.py .workshop/ax
(cd .workshop/ax && go build ./... && go test ./internal/controller/ ./internal/workspace/)

export KO_DOCKER_REPO
export RUNNER_IMAGE=$(cd .workshop/ax && ko build --base-import-paths ./cmd/ax-task-runner)
(cd .workshop/ax && go build -o "$REPO_ROOT/bin/ax" ./cmd/ax)

# Deploy the ax-workers WorkerPool, Redis, and ax-server in ax-system
# (patch-ax-v040.py stripped the ClusterRole/ClusterRoleBinding from deploy/ax-server.yaml;
# delete any leftover grant if you applied an unpatched manifest earlier):
kubectl delete clusterrolebinding,clusterrole ax-server --ignore-not-found
scripts/render.sh optional/B-ax/workerpool.yaml.tmpl | kubectl apply -f -
kubectl apply -f .workshop/ax/deploy/redis.yaml
kubectl -n ax-system rollout status deploy/ax-redis --timeout=180s
sed "s|gs://dberkov-gke-dev3/ate-env/|gs://$BUCKET_NAME/ax/|g" .workshop/ax/deploy/ax-server.yaml \
  | (cd .workshop/ax && ko apply -f -)
kubectl -n ax-system rollout status deploy/ax-server --timeout=180s
# Pre-create the ax-workshop atespace and grant ax-server's ServiceAccount editor on it
# (v0.6.0+ enforces OpenFGA authorization by default):
kubectl ate create atespace ax-workshop 2>/dev/null || true
kubectl ate create access-policy -a ax-workshop -f - 2>/dev/null <<'EOF' || true
bindings:
  - role: editor
    members:
      - user:system:serviceaccount:ax-system:ax-server
EOF
kubectl -n ax-system get pods -l workload=ax-worker     # 2 worker pods Running
kubectl ate get workers -n ax-system                    # 2 Ready workers registered with ateapi
```

`.workshop/ax/deploy/ax-server.yaml` を見てみましょう。`ax-server` は、ワークショップのゲートウェイで見たものと同じ `serviceAccountToken`（audience は `api.ate-system.svc`）と `servicedns.podcert.ate.dev/identity` の `ClusterTrustBundle` 射影ボリュームをマウントしています。これにより、TLS 経由で `ateapi` を呼び出し、`atenet-router` 経由でレディネスチェックをルーティングできるようになります。

#### 2. Workspace と Task を宣言する

[`optional/B-ax/task.yaml.tmpl`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/intro/optional/B-ax/task.yaml.tmpl) を確認してください。ここには `AGENTS.md` と `hello.sh` をシードする `Workspace`（`demo-workspace`）と、それを `/workspace` にマウントして `/bin/sh hello.sh` を実行し、`ax ssh` が機能するように `debug: true` を設定する `Task`（`demo-task`）が宣言されています。

```bash
scripts/render.sh optional/B-ax/task.yaml.tmpl | ax apply -f -
ax get workspaces -a ax-workshop
ax get tasks -a ax-workshop                # PHASE is Suspended: AX creates tasks asleep by default
```

`ax apply` を実行したとき、なぜ `demo-task` は `Suspended` フェーズで作成されたのでしょうか? この 1 つのコマンドの裏側で、`ax-server` は `ax-workshop` atespace を作成し、`demo-task` 専用の `ActorTemplate` を生成し（そのゴールデンスナップショットはバックグラウンドで `ax-workers` 上で実行され、`gs://$BUCKET_NAME/ax/` に書き込まれます）、`demo-task` Actor を `SUSPENDED` 状態で作成しました。

また、`ax` を実行する前にポートフォワードを開始していない点にも注目してください。CLI は現在のアクティブな Kubernetes コンテキスト（`ax ctx`）を調べ、`ax-server` へのバックグラウンドポートフォワード（`ax tunnel list`）を自動的に開いてコマンド間で再利用します。

#### 3. `kubectl ate` で舞台裏を覗く

タスクをレジュームする前に、`ax-server` がそのために作成した Substrate レコードを確認しましょう:

```bash
kubectl ate get atespaces                                     # ax-workshop is listed next to workshop
kubectl ate get actor-templates -a ax-workshop                # demo-task-tmpl-<8-hex-chars> (GOLDEN TAG set after ~15s)
kubectl ate get actors -a ax-workshop                         # demo-task in ACTOR_STATE_SUSPENDED
TMPL=$(kubectl ate get actor-templates -a ax-workshop -o json | jq -r '.actorTemplates[0].metadata.name')
kubectl ate get actor-template "$TMPL" -a ax-workshop -o yaml
```

生成された `ActorTemplate` を、モジュール 2〜4 で手書きしたものと比較してみてください:

- **名前 (`demo-task-tmpl-HASH`)**: `TaskReconciler`（`internal/controller/reconciler.go`）は、イメージと環境変数をハッシュ化してテンプレート名に組み込みます。AX の `Task` と Substrate の `ActorTemplate` はどちらもイミュータブルであるため（[モジュール 3](#4)）、タスクの仕様を変更するには新しいタスク名を使うか、タスクを削除して再作成する必要があります（`ax delete task …` のあと `ax apply -f …` を実行すると、以前の Actor 状態が破棄され、新しいテンプレートダイジェストが生成されます）。
- **エントリポイント (`/ko-app/ax-task-runner`)**: AX はユーザーの `spec.command` をコンテナのエントリポイントとして直接設定することはしません。代わりに、タスクとワークスペースの YAML を `AX_TASK_YAML` と `AX_WORKSPACES_YAML` 環境変数に注入し、ポート 80 で PID 1 として `ax-task-runner` を起動します（`wakeupProbe: /healthz`、`SetupWorkspace` が完了すると `/readyz` が `200 OK` を返します）。
- **ストレージ (`preferredFidelity: SNAPSHOT_FIDELITY_VOLUMES`, `durableDir: /workspace`)**: AX はモジュール 3 パート B で学んだディスク専用のスナップショットフィデリティを使用します。サスペンド時には `/workspace` のみが GCS に保存され、レジューム時には `ax-task-runner` がコールドブートし、`/workspace/.ax/initialized-workspace` を検出してワークスペースのセットアップをスキップし、復元されたファイルに対してコマンドを開始します。

#### 4. レジューム、`ax ssh` での確認、およびサスペンド

タスクを起こして状態を確認しましょう:

```bash
ax resume task demo-task -a ax-workshop
ax get tasks -a ax-workshop                # PHASE: Running, with WORKER-IP assigned
ax describe task demo-task -a ax-workshop  # Conditions: WorkspaceReady=True, Ready=True
```

タスクに `spec.debug: true` が設定されている場合、`ax-task-runner` は `h2c` を使用して [`agent-substrate/env`](#9) のゲスト gRPC サービス（`Process` と `FileSystem`）をポート 80 に多重化します（`internal/metadata/server.go`）。`ax ssh` は `ate-target-actor: ax-workshop/demo-task` gRPC メタデータヘッダーを設定し、`atenet-router` 経由でそれらのサービスに接続します:

```bash
ax ssh demo-task -a ax-workshop -- ls -la /workspace /workspace/.ax
ax ssh demo-task -a ax-workshop -- cat /workspace/AGENTS.md /workspace/run.log
```

`ax-task-runner` はさらに `$AX_METADATA_URL`（`http://127.0.0.1:80`）上でサンドボックス内 HTTP メタデータサーバーも実行しており、エージェントが SDK なしで自身の `Task` や `Workspace` の仕様をイントロスペクションできるようになっています:

```bash
ax ssh demo-task -a ax-workshop -- sh -c 'wget -qO- "$AX_METADATA_URL/metadata/v1alpha1/ax/task"'
ax ssh demo-task -a ax-workshop -- sh -c 'wget -qO- "$AX_METADATA_URL/metadata/v1alpha1/ax/workspaces"'
```

次に `/workspace` にファイルを書き込み、タスクをサスペンドしてワーカーが解放されることを確認し、再度レジュームしてみましょう:

```bash
ax ssh demo-task -a ax-workshop -- sh -c 'echo "saved before sleep" > /workspace/note.txt'
ax suspend task demo-task -a ax-workshop
kubectl ate get actors -a ax-workshop      # demo-task SUSPENDED
kubectl ate get workers -n ax-system       # both ax-workers pods show 0/1000 actors

ax resume task demo-task -a ax-workshop
ax ssh demo-task -a ax-workshop -- cat /workspace/note.txt /workspace/run.log
```

出力にある 2 つの点に注目してください:
1. `/workspace/note.txt` がそのまま残っています（`saved before sleep`）。
2. `/workspace/run.log` に `booted task` 行が **2 行**あります — AX は `SNAPSHOT_FIDELITY_VOLUMES` を使用しているため、レジューム時には `ax-task-runner` がコールドブートし、復元された `/workspace` ディレクトリに対して `spec.command` を再実行します。一方で `/workspace/.ax/initialized-workspace` があることで、`SetupWorkspace` が `AGENTS.md` を上書きするのを防いでいます。

#### 5. Git リポジトリのクローンと egress のロックダウン

`Workspace` は、タスクが `WorkspaceReady` を報告する前に Git リポジトリをクローンすることもできます（`spec.git`）。Actor は**デフォルトで egress がすべて拒否**されており（[モジュール 4](#5)）、AX はまだ `EgressPolicy` を自動アタッチしないため、GitHub からクローンするタスクには最初のレジューム前に `EgressPolicy` を適用する必要があります。

`ax apply` はタスクを `Suspended` フェーズで作成するため、タスクを適用し、まだスリープしている間に [`optional/B-ax/egress-github.yaml`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/intro/optional/B-ax/egress-github.yaml) をその Actor にアタッチしてからレジュームできます:

```bash
ax suspend task demo-task -a ax-workshop
scripts/render.sh optional/B-ax/git-task.yaml.tmpl | ax apply -f -
source scripts/ate-api.sh
egressctl -a ax-workshop apply -f optional/B-ax/egress-github.yaml --actor=repo-task
ax resume task repo-task -a ax-workshop
ax describe task repo-task -a ax-workshop
ax ssh repo-task -a ax-workshop -- ls -la /workspace/env
```

ここで `git` に追加の CA フラグが不要だった理由を確認しましょう（[ラボ A ステップ 5](#9) の `wget --no-check-certificate` との違い）: `egress-github.yaml` は `https` の MITM ルールではなく、ポート 443 上の `tlsPassthrough` ルールを使用しているため、`atenet-egress` は TLS の SNI ホスト名（`github.com`）のみを検査し、暗号化された接続をそのまま転送します。`github.com` が許可され、それ以外のすべてが拒否されることを確認しましょう:

```bash
ax ssh repo-task -a ax-workshop -- sh -c '
  wget -q -T 5 -O /dev/null https://github.com/agent-substrate/env && echo "github.com: reachable" || echo "github.com: FAILED"
  wget -q -T 5 -O /dev/null https://example.com 2>/dev/null && echo "example.com: reachable (should not happen)" || echo "example.com: denied"
'
```

#### 6. ダッシュボードで確認する

[モジュール 6](#7) と同じシグナルを、`ax-workers` プールと `ax-workshop` atespace でフィルタリングして使用します（`workshop.env` の `CLUSTER_NAME` が異なる場合は `ate-cluster` を置き換えてください）:

```bash
make prometheus-ui   # http://localhost:9090
```

| 確認項目 | PromQL |
|---|---|
| AX のプール上のワーカー状態 | `max by ("ate.worker.state") ({"ate.workerpool.workers", "ate.workerpool.name"="ax-workers", cluster="ate-cluster"})` |
| `ax-workers` 上の desired ワーカー数と ready ワーカー数 | `{"ate.workerpool.desired_workers", "ate.workerpool.name"="ax-workers", cluster="ate-cluster"}` vs `{"ate.workerpool.ready_workers", "ate.workerpool.name"="ax-workers", cluster="ate-cluster"}` |
| テンプレート全体のサスペンド/レジューム遅延 | `histogram_quantile(0.95, sum by (le, "ate.actor.operation.name") (rate({"ate.actor.lifecycle.operation.duration_bucket", cluster="ate-cluster"}[5m])))` |

Cloud Console → Logging → Logs Explorer では次を実行します:

```
resource.type="k8s_container"
resource.labels.cluster_name="ate-cluster"
resource.labels.namespace_name="ate-system"
"Actor state changed"
jsonPayload."ate.atespace"="ax-workshop"
```

#### コードを読む

`.workshop/ax` 内で次を確認してください:

- `internal/controller/reconciler.go`: `TaskReconciler.Reconcile` がどのように `Task` + `Workspace` を `Atespace`、ダイジェスト名付き `ActorTemplate`（`TASK-tmpl-HASH`）、`Actor` へと変換し、`/readyz?check=workspace` をポーリングして `WorkspaceReady` および `Ready` コンディションを設定するかを確認できます。
- `internal/substrate/client.go`: `BuildActorTemplate` — この関数が構築する protobuf `ActorTemplate` と、モジュール 2〜4 で手書きした YAML テンプレートを比較してみてください。
- `internal/metadata/server.go`: `ax-task-runner` がどのように `/healthz`、`/readyz`、`/metadata/v1alpha1/ax/{task,workspaces}`、および（`spec.debug: true` の場合）`github.com/agent-substrate/env/guest` をポート 80 上で `h2c` 経由で提供するかを確認できます。
- `internal/workspace/setup.go`: `SetupWorkspace` — `/workspace` 内でファイル、shallow/full の Git クローン、skills ディレクトリ、および初回実行マーカーファイル（`MarkerName`）がどのように初期化されるかを確認できます。

#### クリーンアップ

```bash
ax delete task demo-task -a ax-workshop
ax delete task repo-task -a ax-workshop
ax delete workspace demo-workspace -a ax-workshop
ax delete workspace repo-workspace -a ax-workshop
ax tunnel stop
kubectl ate delete atespace ax-workshop
kubectl delete namespace ax-system --ignore-not-found
```

#### 次へ

他のオプションラボについて[モジュール 7 — まとめ](#8)に戻ってください。

### オプションラボ C — 何がアイドルとみなされるのか? (20 min)

> **クラスタへの影響:** Namespace スコープ。エージェントを変更し、テンプレート `agent-v4` を追加します。ゲートウェイと他の Actor は変更されません。

**目標:** 処理中のリクエストがない状態で実行されるワークロードに対してアイドルサスペンドが何をするかを確認し、Actor がゲートウェイに「ビジーである」ことを伝えることで問題を修正します。

**必要な状態:** モジュール 5 の終了状態: `IDLE_AFTER=3s` のゲートウェイ、スウォーム、およびその egress ポリシー（`make catch-up MODULE=6` でその状態にできます）。`make forward-gateway` を実行したままにしてください（localhost:8081）。

モジュール 5 のステップ 7 では、ゲートウェイをバイパスしたリクエストが凍結されました。このラボではゲートウェイを経由しますが、処理がリクエストの寿命を超えて続きます。

#### 1. バックグラウンドジョブが凍結される

すべての Actor には `POST /jobs?steps=N` があります。これは即座に `202` を返し、1 ステップあたり約 0.3 秒の作業をバックグラウンドで実行します。ゲートウェイ経由で `swarm-13` に約 18 秒分の作業を与えて観察してみましょう:
```bash
curl -s -X POST 'localhost:8081/actors/swarm-13/jobs?steps=60'   # {"heartbeat":false,"steps":60}
while true; do kubectl ate get actor swarm-13 -a workshop; sleep 1; done   # Ctrl-C once it's SUSPENDED
```
`swarm-13` は約 3 秒後に `SUSPENDED` になります。ゲートウェイから見ると、リクエストは 0.5 秒で完了し、その後は何もなかったため、ゲートウェイのルールに従って Actor はアイドル状態とみなされました。ジョブはループの途中で凍結されたのです。

30 秒ほど待ってから `swarm-13` を起こし、一気にログを読み取ってみましょう。ログは実行中の Actor からのみ取得でき、この Actor は 3 秒後には再びスリープします:
```bash
curl -s -o /dev/null localhost:8081/actors/swarm-13/state; kubectl ate logs actor swarm-13 -a workshop | grep 'job step' | grep -v 'gap 0\.'
```
各行は JSON です。ログには同じワーカー上での以前の起動時の行も含まれる可能性があるため、大きなギャップ（gap）がある行だけを残しています。最後の行がジョブが凍結された箇所です:
`{"time":"…","message":"… job step 14/60 (gap 55.8s)"}`。ジョブは凍結した箇所から再開しました。数秒後にもう一度起こすと、さらに十数ステップほど進んでいます。このジョブは、誰かが `swarm-13` に話しかけた直後の 3〜4 秒間だけ実行されます。

#### 2. ゲートウェイにビジーであることを伝える

ゲートウェイはリクエストのことしか知りません。ジョブについて知るためには、ジョブの実行中に Actor から連絡を受ける必要があります。しかし、Actor は自分自身の名前を知らないため、単に「自分はビジーだ」と呼び出すことはできません。すべての Actor のホスト名は `actor` であり、すべてのクローンは同じメモリ状態から開始し、ルーターはリクエストが Actor に到達する前にルーティングヘッダーを取り除くからです。そこでゲートウェイは、各ジョブとともに `Busy-URL` ヘッダーでコールバック URL（`http://gateway.workshop.svc.cluster.local/actors/swarm-13/busy`）を送信します。そこに POST すると、その Actor のアイドルタイマーがリセットされます。ステップ 1 のジョブもそれを受け取っていましたが、`agent-v3` は単に無視していました。

`app/cmd/agent/main.go` で `WORKSHOP(lab-c)` を見つけ、`Heartbeat: true` に設定してください。するとジョブは完了するまで毎秒 `Busy-URL` に POST するようになります（`app/internal/agent/work.go`）。これを新しいテンプレートとしてビルドします。ゴールデンスナップショットは変更できないため、これは `agent-v4` になります:
```bash
make build-agent
scripts/render.sh optional/C-what-counts-as-idle/template.yaml.tmpl | kubectl ate create actor-template -f -
kubectl ate get actor-template agent-v4 -a workshop     # repeat until GOLDEN TAG is set (~25s)
kubectl ate create actor cruncher --template=agent-v4 -a workshop
scripts/egress.sh apply modules/04-make-it-an-agent/manifests/egress-gateway.yaml --actor=cruncher
```
egress ポリシーが重要です。ハートビートはゲートウェイへのアウトバウンド呼び出しであり、新しい Actor にはポリシーがないため、これがないとすべてのハートビートが connection reset になります。ポリシーが egress キャッシュに届くまで 10 秒待ってください（モジュール 4 ステップ 4）。

#### 3. ジョブをもう一度実行する

```bash
curl -s -X POST 'localhost:8081/actors/cruncher/jobs?steps=60'   # {"heartbeat":true,"steps":60}
while true; do kubectl ate get actor cruncher -a workshop; sleep 1; done   # Ctrl-C once it's SUSPENDED
```
今回は `cruncher` がジョブ全体を通して `RUNNING` のまま維持され、終了から約 3 秒後にサスペンドされます。ゲートウェイ上のハートビート数を数えてみましょう:
```bash
curl -s localhost:8081/metrics | grep '^workshop_busy_heartbeats_total'   # one per second of work, ~17
```
このカウンタはゲートウェイ Pod のメモリ内にあるため、ゲートウェイがロールされるたび（ラボ D や F での `make idle-off`/`idle-on`、または任意の `kubectl set env`）に 0 から始まります。1 回の実行の前後で比較してください。`cruncher` はログを読む前に再びサスペンドされてしまったので、Cloud Logging でジョブを確認しましょう。ログが到着するまでジョブ終了後約 15 秒待ってください:
```bash
PROJECT_ID="$(sed -n 's/^PROJECT_ID=//p' workshop.env)"   # your project, not whatever gcloud defaults to
gcloud logging read 'resource.type="k8s_container" AND labels."ate.actor.name"="cruncher" AND jsonPayload.textPayload:"job done"' \
  --project "$PROJECT_ID" --freshness=10m --format='value(jsonPayload.textPayload)'   # …job done: 60 steps in 17.5s, max gap 0.3s
```
ギャップはありません。ジョブは一度も凍結しませんでした。ゲートウェイのログには、ジョブ終了の数秒後のサスペンドが記録されています:
`kubectl -n workshop logs deploy/gateway | grep cruncher`。

次に、同じジョブをルーターに直接送信してみましょう（`make forward-router`、localhost:8080）:
```bash
curl -s -X POST -H 'ate-target-actor: workshop/cruncher' 'localhost:8080/jobs?steps=60'   # {"heartbeat":false,...}
```
`Busy-URL` がないため呼び出す先がなく、`cruncher` は `swarm-13` と同様にジョブの途中で凍結されます。

ゲートウェイ経由のジョブをもう一度実行してください。凍結されていたジョブも一緒に目を覚まし、両方が完了します。Cloud Logging にはそれぞれの `job done` が 1 件ずつ表示され、古い方のジョブは凍結されていた時間と同じだけのギャップ（約 1 分）を報告します。2 つのジョブが CPU を共有するため、それぞれ約 2 倍の時間がかかり、ハートビートも約 2 倍カウントされます。

#### 何が起きたのか
- **アイドルとは「自分の知る限り何も動いていない」という意味です。** ゲートウェイはリクエストを把握しており、今回の変更でハートビートも把握するようになりました。それ以外のサンドボックス内の処理（バックグラウンドジョブ、タイマー、キューコンシューマーなど）は、すべて一緒に凍結されます。
- **起きている状態はサンドボックス全体に対して適用されます。** ハートビートは、それを送信したジョブだけでなくサンドボックス全体を実行状態に保ちます。凍結されていた他の処理もすべて実行できるようになります。
- **判定する側がコールバックを渡します。** Actor は自分自身に名前を付けられないため、通信相手を知っているゲートウェイが URL に名前を埋め込みます。
- **ハートビートは密度と正確性のトレードオフです。** 毎秒チェックされる 3 秒の `IDLE_AFTER` に対しては、毎秒 1 回のハートビートであれば安全です。それより間隔が長いと、ハートビートの合間にジョブが凍結してしまいます。

#### 考えてみよう
- ハングしたジョブはハートビートを送り続けるため、その Actor は決してスリープしません。ジョブが Actor を起こし続けられる時間に上限を設けるか、ジョブが進捗している間だけハートビートを送るようにしましょう。
- `/busy` には認証がありません。ゲートウェイに到達できるものなら何でも、任意の Actor を起こし続けることができます。実際のシステムでは、ジョブごとに `Busy-URL` に署名するか、名前が一致する Actor からのハートビートのみを受け付けるようにします。
- ゲートウェイが 3 秒待つのをやめて、ジョブ側から「完了した」と通知することはできるでしょうか? それができたらどのように活用できるでしょうか?

#### クリーンアップ
```bash
kubectl ate delete actor cruncher -a workshop
scripts/egress.sh delete --actor=cruncher
kubectl ate delete actor-template agent-v4 -a workshop
```
`Heartbeat: true` はそのままにしておいても元に戻しても構いません。いずれにしても `agent-v3` のゴールデンスナップショットは変わりません。

#### 次へ

他のオプションラボについて[モジュール 7 — まとめ](#8)に戻ってください。

### オプションラボ D — タグ、クローン、リバート (20 min)

> **クラスタへの影響:** Namespace スコープ。`buddy` とそのクローンに対して操作を行います。ゲートウェイのアイドルサスペンドを一度オフ（`make idle-off`）にし、最後に再びオン（`make idle-on`）にします。

モジュール 4 以降の終了状態から開始します（先に進みすぎた場合は `make catch-up MODULE=5` で `agent-v3` 上の `buddy` Actor を用意できます）。

**tag**（タグ）は、Actor の外部スナップショットの独自のコピーを取得します。その後に Actor を再度サスペンドしたり削除したりしても、タグがコピーした内容には一切影響しません。タグから新しい Actor を作成したり（**clone**）、状態が分岐した Actor を自分自身の最後のスナップショットへ戻したり（**revert**）することができます。

> **Substrate ソースコードでの事実確認**（`SUBSTRATE_REF` 時点の `cmd/kubectl-ate/internal/cmd/tag.go`、`revert_actor.go`、`actor.go`）: `create tag` が受け取るのは `--actor` と `-a/--atespace` であり、スナップショットフィデリティではありません。ここでの `--scope` はテンプレートに設定する MEMORY/VOLUMES のスナップショットフィデリティではなく、*タグの*公開範囲（`atespace` または `published`）を意味します。また、`revert actor` には **`--tag` フラグが一切ありません**。クラッシュした Actor または実行中の Actor（あるいはノードローカルのスナップショットを持つ一時停止中の Actor）を、それ以降の実行だけを破棄して**自分自身の最後の外部スナップショット**へ戻します。なぜそちらの方が実は実用的なデモになるのかについては、下の「注目ポイント」を参照してください。

**まず、このラボのためにアイドルサスペンドをオフにします。** モジュール 5 のゲートウェイは 3 秒間アイドル状態が続いた Actor をサスペンドしますが、サスペンドは*新しいスナップショットの取得そのもの*です。つまり、`buddy` の「pineapple」スナップショットが `buddy` の最後の発言で上書きされ、さらに `revert` が拒否する `SUSPENDED` 状態になってしまいます。`make idle-off` は `IDLE_AFTER=0s` を設定して `localhost:8081` のゲートウェイポートフォワードを再起動します（ゲートウェイ Pod がロールします）。最後に `make idle-on` を実行して元に戻します。

```bash
make idle-off             # also (re)starts the gateway port-forward; never hand-roll `kubectl port-forward &`
curl -s localhost:8081/chat/buddy -d '{"message":"The secret word is pineapple."}' | jq .reply

# Suspend before tagging. An actor keeps exactly one external snapshot, replaced by its next suspend;
# only a tag survives that. (docs/api-guide.md: "To keep the snapshot a suspend just wrote, tag it with
# CreateTag while the actor is still suspended.")
kubectl ate suspend actor buddy -a workshop
kubectl ate create tag knows-pineapple --actor buddy -a workshop   # --scope defaults to "atespace"
kubectl ate get tags -a workshop

# Clone: a new actor that borrows buddy's tagged snapshot instead of agent-v3's golden snapshot.
kubectl ate create actor buddy-2 --template=agent-v3 --tag knows-pineapple -a workshop
make egress POLICY=modules/04-make-it-an-agent/manifests/egress-gateway.yaml ACTOR=buddy-2
curl -s localhost:8081/chat/buddy-2 -d '{"message":"What is the secret word?"}' | jq .reply   # pineapple

# Same past, same bootID: buddy-2 hasn't suspended yet (idle-suspend is off), so it's running the exact FULL
# snapshot buddy had when you tagged it (module 3's "restore process, same bootID" callout, module 5's
# "clones share a past" callout — this is the same mechanism, just via a tag instead of a golden snapshot).
curl -s localhost:8081/actors/buddy/state   | jq -r .bootID
curl -s localhost:8081/actors/buddy-2/state | jq -r .bootID    # same

# Diverge buddy, then revert it — not to the tag, to its OWN last snapshot (still "pineapple",
# since it hasn't been suspended again).
curl -s localhost:8081/chat/buddy -d '{"message":"Forget that. The secret word is now mango."}' | jq .reply
kubectl ate revert actor buddy -a workshop
curl -s localhost:8081/chat/buddy -d '{"message":"What is the secret word?"}' | jq .reply     # pineapple again
curl -s localhost:8081/actors/buddy/state | jq '{turns, bootID}'                              # turns rolled back; bootID matches buddy-2's

make idle-on              # restore Module 5's IDLE_AFTER=3s
```
アイドルサスペンドがオンの状態で上記の「分岐してからリバート」を動かすには、両方のコマンドが 3 秒以内に実行される必要があります。さもなければ、サスペンダーが先に「mango」をスナップショットしてしまうからです。これがこのラボの裏側にある教訓です。サスペンドを行うものはすべて Actor の唯一の外部スナップショットを置き換えてしまうため、古いスナップショットを保持できるのはタグだけです。

#### 注目ポイント
- **タグのスコープとスナップショットフィデリティは別の設定項目です。** タグの `--scope atespace|published` は誰がそれを読めるか（同じ atespace 内か、公開参照経由で任意の atespace からか）を制御するものであり、MEMORY と VOLUMES のどちらにするかを選ぶものではありません。スナップショットフィデリティはテンプレート作成時に `snapshotConfig.preferredFidelity` で一度だけ設定します（`agent-v3` はモジュール 4 で設定した `SNAPSHOT_FIDELITY_MEMORY` を使用します）。
- **クローンは元の Actor と過去を共有します**（同じ `bootID`、同じ会話履歴）。これはモジュール 5 のゴールデンスナップショットの注記とまったく同じ仕組みですが、共有される時点がテンプレートのゴールデンスナップショットではなく、タグ付けした瞬間である点が異なります。Actor ごとに一意でなければならないもの（生成された ID、乱数シード、取得した認証情報）は、起動時ではなくクローン開始後の最初のリクエスト時に再生成する必要があります。
- **リバートは「このタグに戻る」ではありません。** ターゲットのスナップショットを引数に取ることはなく、クラッシュまたは実行中の Actor の現在の実行（あるいは一時停止中の Actor のノードローカルスナップショット）を破棄し、すでに持っている外部スナップショットを使って `SUSPENDED` 状態へ戻します。それでも、履歴の任意の時点ではなく「最後のサスペンド以降」をスコープとした本格的な「取り消し（undo）」として機能します。過去の任意の時点へ戻したい場合は、Actor を削除して代わりにタグから新しい Actor をクローンします — まさに上記のクローン手順で行ったとおりです。
- リバートは、**スナップショットのフィデリティに含まれるすべて**をロールバックします（`VOLUMES` フィデリティのテンプレートであれば `/data` も含まれます）。
- ユースケース: リスクのあるツール呼び出し前のチェックポイント、会話の分岐（クローン）、直前のターンやツール呼び出しに対する「undo」（リバート）、および準備済みの 1 つの状態から多数の Actor をウォームスタートさせる用途（大規模なクローン — オプションラボ H を参照）。

#### クリーンアップ
```bash
kubectl ate delete actor buddy-2 -a workshop   # if it says "another operation is in progress", wait ~3s for idle-suspend to finish and retry
kubectl ate delete tag knows-pineapple -a workshop
```
（タグより先に Actor を削除してください — タグから作成された Actor は自身の最初のサスペンドまでそのスナップショットを借用しており、Substrate はまだそれを必要とするクローンが存在する状態でタグを削除する操作を阻止しません。）

#### 次へ
他のオプションラボについて[モジュール 7 — まとめ](#8)に戻ってください。

### オプションラボ E — 独自の gRPC クライアント (アウトライン)

> **クラスタへの影響:** Namespace スコープ。自分自身の Actor の一覧取得、作成、サスペンド、レジュームを行うクライアントプログラムを作成します。

**目標:** `kubectl ate` やゲートウェイを経由せず、ateapi を直接操作して Actor の一覧取得、作成、サスペンド、レジュームを行う Go プログラムを作成します。

**必要なもの:** ワークショップの `app/internal/ateclient` パッケージ（`Dial`、`TLSConfig`、ファイルトークン認証情報 — このチェックアウトに含まれていることを確認済み）と、`scripts/ate-api.sh`（すでに `scripts/lib.sh` の `port_forward` をラップしているため、読み込むだけで `kubectl port-forward` を手動実行せずに済みます。bash でも zsh でも動作し、シェルのオプションを変更しません）。

1. `source scripts/ate-api.sh` を実行して `ATE_API_ADDR`、`ATE_TOKEN_FILE`、`ATE_CA_FILE` を取得します。これらは `kubectl-ate` 自身が使用しているものと同じアドレス/トークン/CA です（ポートフォワード経由の `api.ate-system.svc:443`、`api.ate-system.svc` 向けの短命トークン、および `servicedns.podcert.ate.dev/identity` ClusterTrustBundle）。
2. `app/cmd/egressctl/main.go` を `app/cmd/fleetctl/main.go` にコピーし、フラグ解析と `ateclient.Dial` の呼び出しをそのまま残します。`Dial` は `ateapipb.ControlClient` を返し、必要な RPC（`ListActors`、`ResumeActor`、`SuspendActor` など）がすべて揃っています。
3. `list`（ページング付きの `ListActors` — ページングループの形については Substrate の `cmd/kubectl-ate/internal/cmd/actor.go` にある `getActorsCmd` を参照）、`wake NAME`（`ResumeActor`）、および `sleep-all`（`state` が `ACTOR_STATE_RUNNING` のすべての Actor に対する `SuspendActor`）を実装します。
   `ResumeActorResponse` 自体には独自のステータスはなく、Actor（`GetActor().GetStatus()`）と `GetResumed()` ブール値をラップしています。また、ゲートウェイのアイドルサスペンダー（`IDLE_AFTER=3s`、モジュール 5）は、`fleetctl wake` がレジュームしたものを含め atespace 内の*すべての* `RUNNING` 状態の Actor に対して作用するため、`wake` の数秒後に `list` を実行すると再び `SUSPENDED` と表示されます。`wake` の直後に `sleep-all` を実行するか、先に `make idle-off` を実行してください（終了後は `make idle-on` で戻します）。
4. `internal/idle` のテストと同様に、`app/internal/testutil.FakeControl` を使ってフェイクサーバーテストを追加します（`StartFake` は TLS 上でインプロセスのフェイク ateapi を起動します）。注意: このチェックアウト時点では、`FakeControl` は `ListActors` と `SuspendActor`（および EgressPolicy 関連の動詞）を実装していますが、`ResumeActor` は未実装です。そのため、フェイクに対して `wake` のテストを実行する前に小さな `ResumeActor` スタブを追加する必要があります。扱いやすい構成としては、`main` に `run(args []string, out io.Writer) error` を持たせ、テストから `StartFake` のサーバーを指す `-addr`/`-ca-file` を渡して `run` を呼び出すようにすると、実際の CLI と同じ `ateclient.Dial` パスを通ってテストできます。
5. 発展課題: `watch`（一定間隔で `ListActors` をポーリングし、状態遷移を出力する — ポーリング間で Actor リストの差分を取ります）。

ステータス: アウトライン — コントリビューションを歓迎します。

### オプションラボ F — オブザーバビリティの詳細 (30 min)

> **クラスタへの影響:** 共有環境（リバート手順あり）。プロジェクトにアラートポリシーを作成し、2 台のワーカー上のすべての Actor（[ラボ A](#9) と共有している場合はラボ A の Actor も含む）を意図的にクラッシュさせ、プールを 7 分間飽和させます。ステップ 1 の最後にリバートループと `make idle-on` があるため、次へ進む前に必ず実行してください。

モジュール 6 の終了状態（`make catch-up MODULE=7`）から開始します。

> **`SUBSTRATE_REF` の Substrate チェックアウトに対してファクトチェック済み**（`docs/metrics/registry/metrics.yaml`、`internal/ateattr/ateattr.go`、`internal/ateworker/stats.go`）、および本リポジトリの `observability/dashboard.json` と `observability/queries.md` に対応しています。このラボの初期ドラフトからの修正点が 2 つあり、以下にインラインで記載しています。resume 操作のラベル値は `RESUME` ではなく小文字の `resume` です。また、Actor ごとのイベントに対するログベースの指標（ログベースメトリクス）のラベルには必ずテンプレート/プールを使用し、Actor 名は絶対に使用しないでください（ステップ 3 を参照）。

#### 1. フリートがすでに出力している情報に対するアラート

これらのうち 2 つは `observability/queries.md` の定型クエリをそのまま利用しており、残りの 2 つは [モジュール 6](#7) で監視すべきギャップとして学んだシグナルです。すなわち、クラッシュ（誰かが `kubectl ate revert actor` を実行するまで、Actor は直近のスナップショット以降のすべての状態を失います）と、準備完了（ready）なワーカー数が希望（desired）数に追いつかない WorkerPool です。

ポリシーファイルは（`workshop.env` の）`${CLUSTER_NAME}` と `${ATESPACE}` を使用するため、`gcloud` で読み込む前に `scripts/render.sh` で値を展開します。すべてのクエリは自分のクラスタに固定されています。1 つのプロジェクトに複数のクラスタがレポートを送信している場合（共有ワークショッププロジェクトや自分の 2 つ目のクラスタなど）、`cluster` フィルタがないアラートは他のクラスタの状態でも通知を飛ばしてしまいます。

```bash
source scripts/env.sh   # workshop.env into this shell (bash or zsh)
for f in alert-actor-crashes alert-workers-desired-vs-ready alert-resume-latency alert-router-503; do
  scripts/render.sh "optional/F-observability-deep-dive/$f.json" > "/tmp/$f.json"
  gcloud monitoring policies create --project "$PROJECT_ID" --policy-from-file="/tmp/$f.json"
done
```

- **`alert-actor-crashes.json`** は**ログベース**のアラートです。自身の atespace における ateapi の `Actor crashed` レコードに一致し、インシデントに Actor 名を抽出するため、「何かがクラッシュした」だけでなく**どの** Actor がクラッシュしたかを把握できます。（なぜ `ate.actor.crashes` に対するメトリクスアラートにしないのでしょうか？このカウンタの系列は、あるテンプレートの Actor が初めてクラッシュした時点で 1 として生成され、`increase()` には 2 つのサンプルが必要なため、メトリクスアラートでは各テンプレートの最初のクラッシュを見逃します。モジュール 6 の「Crashes」クエリが代わりに累計を表示しているのはそのためであり、累計では**どの** Actor かが分かりません。ログレコードにはそのようなギャップがなく、メトリクスラベルではカーディナリティの問題になる Actor 名も、ログ内であれば問題ありません。）Actor をクラッシュさせてアラートをトリガーします。Actor 自身のコードを触らずに再現できる最も簡単な方法は、Actor が RUNNING 中にそのワーカー Pod を削除することです。
  ```bash
  curl -s localhost:8081/chat/swarm-05 -d '{"message":"Tell me a long story."}' >/dev/null &
  sleep 1; kubectl -n workshop delete pod -l workload=workshop-agent --wait=false
  kubectl ate get actors -a workshop | grep CRASHED
  ```
  それらのワーカー上で RUNNING 中だったすべての Actor がクラッシュします（[ラボ A](#9) を実施済みの場合は、その上の env の Actor も同様です）。Logs Explorer で手動検索する場合も同じレコードを指定します。
  ```
  resource.type="k8s_container"
  jsonPayload."ate.actor.state"="crashed"
  ```
  これには Actor 名（`ate.actor.name`、`ate.actor.uid`）と実行中だった操作（`ate.actor.operation.name`）が含まれます。**理由**を確認するには、Actor 自体を読み取ります。`kubectl ate get actor NAME -a workshop -o yaml` を実行すると、`status.crash.message` と `crashTime` が表示されます（上記の Pod 削除の場合は `"worker pod went away while hosting the actor"` と記録されます）。CRASHED の Actor は CRASHED のまま残るため、次に進む前に**すべての Actor を復旧**させてください。
  ```bash
  for ns in workshop ate-env; do                  # ate-env only exists if you did lab A
    for a in $(kubectl ate get actors -a "$ns" 2>/dev/null | awk '/CRASHED/{print $2}'); do
      kubectl ate revert actor "$a" -a "$ns"      # back to SUSPENDED from its last snapshot
    done
  done
  ```
- **`alert-workers-desired-vs-ready.json`** は、`agents` WorkerPool の準備完了（ready）ワーカー数が要求（desired）数を下回る状態が 5 分間続いた場合に発火します。ワークショップの 2 レプリカプールでクラスタを壊さずに（ノード容量を過剰要求したり、クォータを減らしたりせずに）意図的にトリガーするのは難しいため、本番環境で実際に運用するアラートとして読み取ってください。メトリクスレジストリの注記にあるとおり、*「原因は通常、空のノードプール、クォータ不足、または起動できないワーカー Pod です。」*
- **`alert-resume-latency.json`** と **`alert-router-503.json`** はライブ環境でより簡単にトリガーできます。後者を試すには、アイドルサスペンドをオフにして一度使用されたワーカーが解放されないようにし（`internal/idle/idle.go`：`IdleAfter` ≤ 0 は何もしない）、両方のワーカーを 7 分間飽和させます。待機中のリクエストがルータの 60 秒バジェットに達してエラーターンが増加し、負荷の実行中にアラートの 5 分間条件が成立します。
  ```bash
  make idle-off                            # IDLE_AFTER=0s; restarts the gateway port-forward
  CONCURRENCY=4 DURATION=420 make load     # ~7 min; the alert fires after ~5–7 min
  make idle-on                             # IDLE_AFTER=3s again: step 5 needs a free worker
  ```
  （デフォルトの 180 秒の負荷では、5 分間の条件が完了する前に終了してしまいます。）すでに（この後にある）[ラボ G](#9) を実施済みの場合は、その HPA が負荷に応じてプールを拡張し、エラーが 10% に達しない可能性があるため、先に HPA を削除し（`kubectl -n workshop delete hpa agents`）、後で再適用してください。

#### 2. チャット成功率の SLO
Cloud Console → Monitoring → SLOs で、ゲートウェイに対するリクエストベースの SLO を作成します。
good = `workshop_chat_turns_total{outcome="ok", cluster="ate-cluster"}`、total = `workshop_chat_turns_total{cluster="ate-cluster"}`（`CLUSTER_NAME` が異なる場合は `ate-cluster` を置き換えてください）、ターゲット 99%、ローリング 1 日。
ステップ 1 の `IDLE_AFTER=0s` 実行中にエラーバジェットが消費される様子を確認してください。

#### 3. ログベースの指標としての使用イベント — Actor ではなくテンプレート/プールでラベル付け
各ワーカーはポーリングティックごとに Actor ごとの `"Actor usage sampled"` ログ行を出力します（`internal/ateworker/stats.go`）。これには CPU、メモリ、および ID が含まれますが、メトリクス系列ではなく**ログとして**出力されます。これは特に Actor ID を含んでいる**ため**です。モジュール 6 では `ate.template.name` ラベル付きメトリクスについてこの点を説明しましたが、これらのイベントから独自のログベースの指標を構築する際も同じルールが適用されます。目視確認用のログフィルタには Actor ID を残しつつ、メトリクスラベルには絶対に昇格させないでください。

```bash
gcloud logging metrics create actor_usage_events --project "$PROJECT_ID" \
  --description="Actor usage samples, labeled only by template and pool (never actor — cardinality)" \
  --log-filter='resource.type="k8s_container" AND jsonPayload.msg="Actor usage sampled"'
```
メトリクスの設定画面（Logs Explorer → 新しい指標 →「指標に変換」パネル、または Metrics Explorer → 編集）で、`jsonPayload."ate.template.name"` と `jsonPayload."ate.workerpool.name"` のラベル抽出ツールを追加します（`jsonPayload."ate.actor.name"` は**追加しない**でください）。（`gcloud logging metrics create` にはラベル抽出ツール用のフラグがないため、この部分はコンソールで行います。`jsonPayload.` プレフィックスに注意してください。`ateworker` の使用サンプルと `ateapi` の `Actor state changed` レコードはどちらも `jsonPayload` 内に `ate.*` を保持します。）Metrics Explorer でテンプレート別にグループ化してチャート化すると、Actor ごとの時系列データを一切作成することなく、`make load` の下でどの*テンプレート*が最も多くの使用イベントを生成しているかを把握できます。

特定の 1 つの Actor の使用イベントを詳しく調べるには（メトリクスではなくログ検索であるため、カーディナリティ制限は適用されません）、Logs Explorer を直接使用します。
```
resource.type="k8s_container"
jsonPayload.msg="Actor usage sampled"
jsonPayload."ate.actor.name"="swarm-01"
```

#### 4. ワークショップダッシュボードの拡張
`agents` プールにおけるワーカー使用率（起動中の Actor 数（ゲートウェイ）と希望ワーカー数（Substrate）の比率）を表すタイルを `observability/dashboard.json` に追加し、`make dashboards` を実行します。ダッシュボードがインプレースで更新されます。
`bash scripts/test/dashboards_test.sh` は編集内容をリントします（12 列グリッド、すべてのタイルにタイトルがあること、ドット区切りの名前が引用符で囲まれていること、少なくとも 10 個のクエリがあること）。

```json
{
  "xPos": 0, "yPos": 36, "width": 6, "height": 4,
  "widget": {
    "title": "Worker utilization (awake actors / desired workers, pool agents)",
    "xyChart": {
      "dataSets": [{
        "timeSeriesQuery": {"prometheusQuery": "max(workshop_actors_awake) / max({\"ate.workerpool.desired_workers\", \"ate.workerpool.name\"=\"agents\"})"},
        "plotType": "LINE", "legendTemplate": "utilization"
      }],
      "yAxis": {"label": "ratio", "scale": "LINEAR"}
    }
  }
}
```
これを `mosaicLayout.tiles` の新しい要素として追加します（ダッシュボードの最後のタイルは現在 `yPos: 32`、`height: 4` で終わっているため、`yPos: 36` が次の空き行になります）。

#### 5. トレース
`kubectl ate` はリクエスト時にトレースコンテキストを伝播しますが、自身のスパンはどこにもエクスポートしません。GKE マネージドコレクタ経由で OTLP を Cloud Trace にエクスポートするのは Substrate のサーバーサイドコンポーネント（ateapi、atenet-router、atelet）です。コマンドごとに `--trace` で有効にすると、生成されたトレース ID が出力されるため、Cloud Trace でその特定の呼び出しを見つけることができます。

```bash
kubectl ate --trace resume actor buddy -a workshop
# stderr: Tracing enabled. Trace ID: <32 hex chars>
```
（`buddy` がすでに RUNNING の場合は、実際に resume が発生するように先にサスペンドしてください: `kubectl ate suspend actor buddy -a workshop`。）

Cloud Trace → Trace Explorer を開き、出力されたトレース ID を「特定のトレースを検索」に貼り付けて、その 1 回の resume に対するスパンの内訳を確認します。ateapi のステップ（`step.AssignWorker`、`step.CallAteletRestore` など）、atelet のスナップショットのダウンロードと OCI の準備、そして `ateworker-gvisor` スパンが表示されます。最後のスパンには `ate.otlp.relay=relay` タグが付いています。ateworker は独自のネットワークを持たないサンドボックス内で動作するため、atelet が代わりに OTLP をリレーしています。データプレーンのトラフィック（ルータが実際のチャットリクエストを転送する処理）は 1% でサンプリングされるため、ランダムサンプルに resume が含まれるのを待つよりも、このコマンドごとのトレース ID を使う方が*特定の*呼び出しを確実に見つけられます。

スパンにも Actor ID が含まれています。Trace Explorer でスパン属性 `ate.actor.name` = `buddy` でフィルタリングすると、失敗したものを含め、その Actor に対するトレース済みのすべての操作が一覧表示されます。

**トレースをログに結合する。** そのリクエストの処理中に書き込まれたすべての Substrate ログレコードには、同じ ID がトップレベルの `trace_id` フィールドとして含まれています（エントリ自体の `trace` フィールドは空のままなので、Cloud Logging が自動でリンクすることはありません）。Logs Explorer で次のように検索します。
```
resource.type="k8s_container"
jsonPayload.trace_id="<the ID the CLI printed>"
```
これにより、ateapi（`Picked worker`、リース、`Actor state changed`）、atelet（`Image cache hit`、`Restore timing breakdown`）、ateworker（`About to run runsc restore`、`Wakeup probe reached 200`）の 3 つのコンポーネントにまたがるリクエストの記録が得られます。
トレースされなかったリクエストのレコードにも `trace_id` は含まれますが、`trace_flags` が `00` になっており、サンプリングされていないためスパンは存在しません。

**リストア時間の内訳を確認する。** `Restore timing breakdown` レコードを開きます。`ate.actor.restore.duration.*` フィールドは resume をフェーズごとに分割しており（`total` と各ステップ）、`ate.snapshot.kind` はどのスナップショットから復元されたかを示します。1 つの Actor の resume を比較するには次のように検索します。
```
resource.type="k8s_container"
jsonPayload.msg="Restore timing breakdown"
jsonPayload."ate.actor.name"="buddy"
```

#### クリーンアップ
```bash
gcloud monitoring policies list --project "$PROJECT_ID" --filter='displayName~"^Workshop:"' \
  --format='value(name)' | xargs -r -n1 gcloud monitoring policies delete --project "$PROJECT_ID" --quiet
gcloud logging metrics delete actor_usage_events --project "$PROJECT_ID" --quiet
```

#### 次へ
[モジュール 7 — まとめ](#8) に戻り、残りのオプションラボを確認してください。

### オプションラボ G — WorkerPool のオートスケール (30 min)

> **クラスタへの影響:** クラスタ全体に影響（クリーンアップ手順あり）。クラスタ唯一の `external.metrics.k8s.io` APIService を占有し、`agents` に HPA を設定します。[ラボ H](#9) の前にクリーンアップを実行してください。

**目標:** 固定の `replicas: 2` ではなく、アイドルサスペンド（モジュール 5）とキャパシティが連携して動作するよう、需要に応じてワーカー数を増減させます。

**前提条件:** モジュール 5 の終了状態（スウォーム、`IDLE_AFTER=3s`）。このラボでは独自の Prometheus を起動するため、モジュール 6 の Managed Prometheus には依存しませんが、動作の監視にはモジュール 6 のダッシュボードを使用します。

これは、[オプションラボ H](#9) の agent-swarm が `conf-workers` プール（`manifests/autoscaling.yaml.tmpl`）に対して実行しているのと同じオートスケーラーを、`agents` プール向けに設定したものです。

> **1 つのクラスタで `external.metrics.k8s.io` を提供できるアダプタは 1 つだけです。** このラボはここに prometheus-adapter を登録し、ラボ H の `hack/deploy.sh up` も同様の登録を行います（別のアダプタがすでに保持している場合は実行を拒否します）。ラボは 1 つずつ実施し、先にもう一方のラボのクリーンアップを実行してください。

#### 1. WorkerPool はすでにスケーラブルです

WorkerPool CRD には `/scale` サブリソースが組み込まれているため、標準の `HorizontalPodAutoscaler` で Deployment と同様に直接ターゲット指定できます。
```bash
kubectl get crd workerpools.ate.dev -o yaml | grep -A3 subresources
kubectl -n workshop get workerpool agents -o jsonpath='{.status}{"\n"}'   # replicas, readyReplicas, selector
```

#### 2. シグナル: ワーカー需要（Worker Demand）

WorkerPool にとって CPU は適切なシグナルではありません。ワーカーの CPU 使用率は、ワーカーを**待っている**リクエストについては何も教えてくれませんが、ワーカーを増やすことで解決するのはまさにその待機リクエストだからです。Substrate は需要の両側面をエクスポートします。

- `ate.worker.state` 別の `ate.workerpool.workers`（ateapi）: 少なくとも 1 つの Actor をホストしているワーカーの数（`partial` または `at_capacity`）。ワークショップのビジー状態のワーカーは `at_capacity` ではなく `partial` として表示されます。この状態は CPU ではなく Actor スロット数（ateworker のデフォルト 1000 のうちの 1 つ）をカウントしているため、両方を合算します。
- `atenet.router.parking.active`（atenet-router）: ルータでワーカーを待って待機中（parked）のリクエスト数（モジュール 5 の 60 秒パーキングバジェット）。それぞれが 1 つのシートを必要とし、ワークショップのワーカーには 1 シートがあります（CPU 上限 1、Actor あたり 1 CPU）。

したがって、**需要（ワーカー数）= ビジーワーカー数 + ceil(待機中リクエスト数 / ワーカーあたりのシート数)** となります。HPA のターゲットはレプリカあたり 1 であるため、2〜4 の範囲でまさにその数のワーカーを要求します。

#### 3. Prometheus、prometheus-adapter、HPA のインストール

`autoscaling.yaml.tmpl` は、`atenet-router` と `ate-api-server` を 5 秒ごとにスクレイプする小規模な Prometheus（Managed Prometheus でも動作しますが、取り込み遅延により HPA の反応が 1 分遅れます）、1 つの外部ルール（上記の計算式である `workshop_worker_demand`）を持つ prometheus-adapter、および HPA をデプロイします。APIService は別ファイルになっており、最後に適用します。バックエンドが準備できていない状態で APIService を適用すると、クラスタ全体の API ディスカバリが壊れるためです。
```bash
scripts/render.sh optional/G-hpa-workerpool/autoscaling.yaml.tmpl | kubectl apply -f -
kubectl -n workshop rollout status deploy/workshop-prometheus deploy/workshop-prometheus-adapter --timeout=180s
scripts/render.sh optional/G-hpa-workerpool/autoscaling-apiservice.yaml.tmpl | kubectl apply -f -
kubectl get apiservice v1beta1.external.metrics.k8s.io        # AVAILABLE True after ~30s
kubectl get --raw /apis/external.metrics.k8s.io/v1beta1/namespaces/workshop/workshop_worker_demand | jq '.items[].value'
kubectl -n workshop get hpa agents                           # TARGETS n/1, not <unknown>
```
最初の約 30 秒間に `kubectl describe hpa agents` で `FailedGetExternalMetric` イベントが発生するのは想定内です。Prometheus が何かをスクレイプする前にアダプタが応答するためです。`TARGETS` に数値が表示されると発生しなくなります。

#### 4. 負荷をかける
```bash
kubectl -n workshop get hpa agents -w &     # stop it with `kill %1` when you're done
CONCURRENCY=4 make load
```
2 台のワーカーに対して同時に 4 つのチャットを送ると、2 つの Actor がワーカーを取得し、残りの 2 つがルータで待機し、需要は 4 に跳ね上がります。バーストから約 15〜30 秒以内にプールが拡張され、新しいワーカーはすべてテンプレートのゴールデンスナップショットから起動するため、スケールアウトしてもモジュール 2 で学んだウォームスタートの仕組みは変わりません。負荷テストの「==> status codes」サマリーを、モジュール 6 で固定 2 ワーカーに対して実行した際の結果と比較してみてください。

ダッシュボードでも同じ様子を確認できます。状態別の `ate.workerpool.workers`（モジュール 6）、および `{"ate.workerpool.desired_workers", "ate.workerpool.name"="agents", cluster="ate-cluster"}`（`CLUSTER_NAME` が異なる場合は `ate-cluster` を置き換えてください）を確認してください。負荷が止まると、ゲートウェイは 3 秒以内にすべての Actor をアイドルサスペンドし、需要は 0 に下がり、HPA の 2 分間のスケールダウンウィンドウの後にプールは 2 に縮小します。

#### 注目すべきポイント
- **アイドルサスペンドとオートスケーリングは 1 つのループの両輪です。** アイドルサスペンドは既存のワーカー上のシートを解放し、HPA はシートが不足したときにワーカーを追加します。アイドルサスペンド（`IDLE_AFTER=0s`）がなければ、一度でも会話したすべての Actor がシートを占有し続け、需要が下がらず、プールは `maxReplicas` に張り付いたままになります。
- **ノード容量も `maxReplicas` に追従する必要があります。** モジュール 5 のオーバーサブスクリプションの教訓はノードにも当てはまります。4 ワーカー × 250m CPU / 1Gi リクエストはワークショップの 2 台のノードに収まりますが、`maxReplicas` をさらに増やすにはクラスタオートスケーリングまたはより大きなノードプールが必要になり、そうでなければ新しいワーカーは `Pending` のままになります。
- **ルータは共有されています。** `atenet.router.parking.active` には atespace ラベルがないため、他のプール（ラボ A の `ate-env`、ラボ B の `ax-workers`、ラボ H の `conf-workers`）向けに待機中のリクエストもここでの需要としてカウントされます。

#### クリーンアップ
上記のディスカバリと同様の理由から、APIService を最初に削除します。
```bash
scripts/render.sh optional/G-hpa-workerpool/autoscaling-apiservice.yaml.tmpl | kubectl delete -f - --ignore-not-found
scripts/render.sh optional/G-hpa-workerpool/autoscaling.yaml.tmpl | kubectl delete -f - --ignore-not-found
kubectl -n workshop patch workerpool agents --type merge -p '{"spec":{"replicas":2}}'
```

#### 次へ
[モジュール 7 — まとめ](#8) に戻り、残りのオプションラボを確認してください。

### オプションラボ H — 50:20 構成の agent-swarm (30 min)

> **クラスタへの影響:** クラスタ全体に影響（クリーンアップ手順あり）。`external.metrics.k8s.io` APIService を占有し（先に [ラボ G](#9) のクリーンアップを実行してください）、元に戻らない `atenet-router` フラグをパッチ適用し、フルスケール時には約 11.5 GiB のノードメモリを必要とします。ラボ I の前にクリーンアップを実行してください。

[agent-swarm](https://github.com/moficodes/agent-swarm) は、カンファレンス向けのリファレンスデモです。オートスケールされる WorkerPool（`conf-workers`、2〜5 Pod）上の 50 個の参加者 Actor（`attendee-01`…`attendee-50`）と、プレゼンター用の「ステージ」UI で構成されています。そのゲートウェイは下り（egress）の代わりに**リレー**を使用します。Actor 自体は外部通信（egress）を一切持たず、自ら外部を呼び出す代わりに `model_call` ステップを返し、ゲートウェイが Gemini を呼び出して結果をルータ経由で送り返します。モジュール 4 の「ゲートウェイのみが外部通信する（gateway-only-egress）」パターンと比較してみてください。

各 `conf-workers` Pod は同時に `DEMO_CONF_ACTORS_PER_WORKER` 個の Actor をホストします（デフォルトは 4）。`hack/deploy.sh` はワーカーの CPU 上限を「その数分の CPU + 500m」に設定し、各 Actor は 1 CPU を要求するため、この上限によってシート数が決まります（[モジュール 5](#6) の共有バジェットルール）。デフォルトの最大 5 ワーカーでは、50 人の参加者のうち 20 人が同時に実行され、残りはサスペンド状態で待機します。HPA はワーカー需要（`partial` または `at_capacity` のワーカー数 + ルータで待機中の `DEMO_CONF_ACTORS_PER_WORKER` リクエストごとに 1 ワーカー）に基づいてプールをスケーリングします。

> **agent-swarm のチェックアウトに対してファクトチェック済み** — `README.md`、`hack/deploy.sh`、`manifests/workerpool.yaml.tmpl`、`manifests/actortemplate.yaml.tmpl`、`go.mod` に基づきます。
> - agent-swarm は、このワークショップの `SUBSTRATE_REF` と同じ `go.ate.dev/substrate v1.0.0` をピン留めしている必要があり、`manifests/workerpool.yaml.tmpl`（`apiVersion: ate.dev/v1`、`sandboxClasses`）、`manifests/actortemplate.yaml.tmpl`（`preferredFidelity: SNAPSHOT_FIDELITY_MEMORY`、`cpuMillicores`/`memoryBytes`、`sandboxConfig` や `storageLocation` なし）、および `conf-gateway` 用の OpenFGA `access-policy` を備えている必要があります。
> - ゲートウェイイメージは `ko` ではなく **`docker buildx`** でビルドされます（`hack/deploy.sh` の `conf_build_gateway` が `docker buildx build --platform=linux/amd64 --push` を実行します）。`ko` で解決されるのは*ワーカー*イメージ（`manifests/workerpool.yaml.tmpl` 内の `ko://go.ate.dev/substrate/cmd/ateworker-gvisor`）のみです。すべてを自身の `KO_DOCKER_REPO` にプッシュする点には変わりありません（`hack/deploy.sh` は Docker ビルドのターゲットレジストリとしてもこの環境変数を再利用します）が、`ko` に加えて `buildx` を備えた `docker` がインストールされている必要があります。
> - **`--patch-router` を維持してください。** agent-swarm の `hack/deploy.sh` は、`atenet-router` に対して少なくとも 60 秒の `--parked-request-budget`、60 秒以上の `--route-timeout`、および 120 秒以上の `terminationGracePeriodSeconds` を要求し、そうでない場合はデプロイを拒否します。このワークショップの `install-substrate.sh` はバジェット（60 秒）と猶予期間（120 秒）を設定しますが、その変更前にインストールされたクラスタには Substrate のデフォルトである 60 秒の猶予期間が残っているため、`hack/deploy.sh up` は「needs these changes」エラーで失敗します。`--patch-router` はこのケースをカバーします（3 つすべてを設定し、記載どおり削除時に元には戻されません）。

#### 始める前に

agent-swarm は、`go.mod` にピン留めされた Substrate バージョンがクラスタ上で動作していない限りデプロイを拒否します。`main` ブランチは更新されるため、イベント前に `SUBSTRATE_REF` とのピン留めを再確認してください。
```bash
git clone https://github.com/moficodes/agent-swarm .workshop/agent-swarm
grep 'substrate ' .workshop/agent-swarm/go.mod     # expect v1.0.0, the SUBSTRATE_REF in workshop.env
```
バージョンが異なる場合、`hack/deploy.sh up` は停止してピン留めされたバージョンとクラスタのバージョンを表示します（agent-swarm の README には「Bumping Substrate」セクションがあります）。当日にどちらかのバージョンを更新するのではなく、ピン留めが一致する agent-swarm のコミットを使用してください。

agent-swarm の `hack/create-cluster.sh` と 1 回限りの `setup-gcp` プロジェクトセットアップはスキップします。ワークショップのクラスタと `make gcp` ですでに両方がカバーされています（GKE 1.37、アップグレード凍結、スナップショットバケット、レジストリ、Workload Identity バインディング）。

また、ワークショップの通常のツールに加えて、`buildx` プラグイン付きの `docker` も必要になります。

クラスタをワークショップと共有する際の注意点が 2 つあります。
- agent-swarm はクラスタの `v1beta1.external.metrics.k8s.io` APIService として prometheus-adapter をインストールするため、別のアダプタ（Stackdriver アダプタ、KEDA、または [ラボ G](#9) の prometheus-adapter）がすでにそれを提供している場合は実行を拒否します。ラボ G を実施した場合は、先にそのクリーンアップを実行してください。
- ワーカーはワークショップの `agents` プールと同じ 2 台のノードに配置されます。デフォルトの 4 シートでは、各 `conf-workers` Pod が 500m CPU と 2304Mi メモリ（シートあたり 512Mi + 256Mi）を要求するため、5 台で合計約 11.5 GiB を消費します。Pod が `Pending` のままになる場合は、先に `make teardown` を実行するか、`DEMO_CONF_MAX_WORKERS` を下げてください。

#### デプロイ

`source scripts/env.sh` は（ワークショップ全体で必須の）`PROJECT_ID` をエクスポートしますが、`hack/deploy.sh` は「`PROJECT_ID` が設定されているか」のみをモック対 Gemini の切り替えスイッチとして扱います（このワークショップの `MOCK_LLM` は**読み取りません**）。そのため、デフォルトでは新しい `conf-gateway` GSA を通じて実際の Gemini 呼び出しを行う形でデプロイされます。代わりにモック応答を使いたい場合は、`PROJECT_ID` を未設定にしたサブシェルで実行してください。

```bash
source scripts/env.sh   # workshop.env into this shell (bash or zsh)
cd .workshop/agent-swarm
export KO_DOCKER_REPO BUCKET_NAME VERTEX_LOCATION="$REGION" KO_DEFAULTPLATFORMS   # KO_DEFAULTPLATFORMS: linux/amd64 unless workshop.env says otherwise
# Optional, with defaults: DEMO_CONF_ACTORS=50 DEMO_CONF_MIN_WORKERS=2 DEMO_CONF_MAX_WORKERS=5 DEMO_CONF_ACTORS_PER_WORKER=4
( export PROJECT_ID; hack/deploy.sh up --patch-router )        # real Gemini calls, or:
( unset PROJECT_ID;  hack/deploy.sh up --patch-router )        # mock replies, no model cost
cd "$REPO_ROOT"
scripts/forward.sh conf-gateway ate-demo-conf svc/conf-gateway 8090 80   # never hand-roll `kubectl port-forward &`
open "http://localhost:8090/stage?key=$(kubectl get secret conf-gateway -n ate-demo-conf -o jsonpath='{.data.PRESENTER_TOKEN}' | base64 -d)"
```
`?key=` は Cookie を設定して `/stage` へリダイレクト（303）します（ブラウザ向けの動作です）。`curl` からアクセスする場合は、代わりにキーをヘッダーとして送信します: `curl -H "X-Presenter-Key: $KEY" localhost:8090/stage`。`hack/deploy.sh down` の後に再度 `up` を実行した場合は、Service の Pod が変わっているため、同じ `scripts/forward.sh` 行をもう一度実行してください。
2 つの `hack/deploy.sh up` 行は両方ではなく、どちらか一方を選択して実行してください。

#### 確認すべきポイント
- `manifests/actortemplate.yaml.tmpl`: `preferredFidelity` は `SNAPSHOT_FIDELITY_MEMORY`（`v0.5.0` より前は `onCommit: SNAPSHOT_CONTENT_SCOPE_FULL`）であり、`durableDir` は一切ありません。会話履歴はチェックポイントされた Actor のメモリ内にのみ存在するため、サスペンド/レジューム（またはワーカー Pod の喪失）の際にはファイルではなくメモリスナップショットを通じて復元する必要があります。
- ステージヘッダー: Pod 数（「3 of 5」、または HPA がプールをリサイズしている間は「scaling N → M」）、シート数（Pod 数 × Pod あたりのシート数）、オーバーサブスクリプション比率（参加者数 ÷ シート数）が、ルータで待機中のターン数の横に表示されます。各ワーカーカードには、そのシートと各シート内の Actor が一覧表示されます。いくつかの参加者スロットから同時にチャットを送信し、`kubectl -n ate-demo-conf get hpa conf-workers -w` でプールが増える様子を観察してください。バーストから約 20 秒以内に拡張され、バースト終了から 5 分後に縮小します。
- ステージビューのライブワーカー状態および Actor 状態: これらをワークショップダッシュボードのクエリと照合し、対象をこの atespace に切り替えて確認します。`observability/dashboard.json` と `observability/queries.md` は `workshop`/`agents` に固定されているため、[オプションラボ A](#9) が `ate-env` に対して行ったようにアドホックな PromQL を使用してください。

  | 確認事項 | PromQL |
  |---|---|
  | `conf-workers` のワーカー状態 | `max by ("ate.worker.state") ({"ate.workerpool.workers", "ate.workerpool.name"="conf-workers", cluster="ate-cluster"})` |
  | 2〜5 ワーカー上の 50 人の参加者: desired と ready の比較 | `{"ate.workerpool.desired_workers", "ate.workerpool.name"="conf-workers", cluster="ate-cluster"}` と `{"ate.workerpool.ready_workers", "ate.workerpool.name"="conf-workers", cluster="ate-cluster"}` |
  | `attendee-NN` のレジュームレイテンシ | `histogram_quantile(0.95, sum by (le, "ate.actor.operation.name") (rate({"ate.actor.lifecycle.operation.duration_bucket", "ate.template.name"="conf-agent", cluster="ate-cluster"}[5m])))` |

  `observability/queries.md` と同様、これらは `cluster="ate-cluster"` に固定されています（Managed Prometheus はクラスタ単位ではなくプロジェクト単位であるため）。自身の `CLUSTER_NAME` が異なる場合はマッチャーを変更してください。

  Logs Explorer では、ラボ A と同様に atespace ラベルを切り替えます。
  `resource.type="k8s_container"`、`"Actor state changed"`、`jsonPayload."ate.atespace"="ate-demo-conf"`（ateapi は `labels` ではなく `jsonPayload` に atespace を書き込みます）。
- `substrate-gaps.md`: メンテナによる「Substrate がまだ対応していないこと」のリストです。[モジュール 7](#8) の制限事項リストと比較してみる価値があります。

#### クリーンアップ
```bash
cd .workshop/agent-swarm
hack/deploy.sh down
cd "$REPO_ROOT" && make stop-forwards
```
`hack/deploy.sh down` を実行してもルータのフラグと `conf-gateway` サービスアカウントの IAM バインディングは残ります。これらも削除したい場合に実行する `gcloud` コマンドが画面に出力されます。

#### 次へ
[モジュール 7 — まとめ](#8) に戻り、残りのオプションラボを確認してください。

### オプションラボ I — microVM サンドボックスクラス (45–60 min)

> **クラスタへの影響:** クラスタを変更します。ネストされた仮想化（nested-virt）のノードプール（追加の `c3-standard-4` 1 台、削除するまで課金されます）とクラスタ全体の `SandboxConfig` を追加します。**プールに Taint を設定してください**（ステップ 1）。Taint を設定しない場合、そのノード上で取得された gVisor スナップショットを別の場所でリストアしようとするとクラッシュします。

**目標:** gVisor ではなく Substrate の microVM サンドボックスクラス（`ateworker-microvm`: Cloud Hypervisor 上の Kata ゲスト）で同じエージェントを実行し、分離性、コールドスタート、スナップショットサイズを比較します。

**前提条件:** モジュール 5 の完了（`agent-v3`、`buddy`、ゲートウェイ）、および `make install` で `.workshop/substrate` にクローンされた `SUBSTRATE_REF` の Substrate チェックアウト。microVM はオプトインであり、無条件にインストールされる gVisor よりも多くのセットアップ（`/dev/kvm` を持つノードプール、バケット内の VM アセット、microVM クラス用にビルドされたワーカーイメージ）を必要とします。2026-09-28 時点の GKE クラスタで実行してください。

```bash
source scripts/env.sh    # workshop.env into this shell (bash or zsh): PROJECT_ID, BUCKET_NAME, KO_DOCKER_REPO, …
```

1. **ネストされた仮想化ノードプールを作成し、Taint を設定する。** `--enable-nested-virtualization` によりノードに `/dev/kvm` が公開され、`workshop-pool=microvm` はステップ 3 の WorkerPool が選択するラベルになります。
   ```bash
   gcloud beta container node-pools create microvm --project "$PROJECT_ID" \
     --cluster "$CLUSTER_NAME" --location "$CLUSTER_LOCATION" \
     --machine-type c3-standard-4 --num-nodes 1 --enable-nested-virtualization \
     --node-labels=workshop-pool=microvm \
     --node-taints=ate.dev/sandboxClass=microvm:NoSchedule
   kubectl get nodes -l workshop-pool=microvm      # Ready about 15s after the command returns
   ```
   **この Taint が必要な理由:** gVisor の WorkerPool（`agents`、ラボ H の `conf-workers`、ラボ A およびラボ B のプール）には nodeSelector がなく、`ate.dev/sandboxClass=gvisor:NoSchedule` のみを許容（tolerate）するため、この Taint がないとそれらの Pod もこのノードに配置されてしまいます。ネストされた仮想化 CPU は `vmx` 機能を公開するため、そのノードで取得した gVisor スナップショットを通常のノード上でリストアしようとすると失敗し（`runsc restore … incompatible FeatureSet: missing features: map[vmx:{}]`）、Actor が CRASHED 状態になります。任意のキーではなく `ate.dev/sandboxClass=microvm:NoSchedule` を使用してください。`atelet` DaemonSet は `ate.dev/sandboxClass:NoSchedule` を許容しますが、ノード上に `atelet` がないと `/dev/kvm` デバイスプラグイン（`ate.dev/kvm`）が登録されず、`agents-vm` が `Pending` のままになります。
   リージョンクラスタの場合、`--num-nodes` はゾーンごとのノード数になります。
2. **microVM アセットをステージングし、`SandboxConfig` を適用する。** `ate-setup deploy sandboxconfig --sandbox-classes=microvm` は、cloud-hypervisor、virtiofsd、および Kata ゲストのカーネルと rootfs をダウンロードして専用のアセットバケット（`gs://${BUCKET_NAME}-assets/microvm-assets/`）にアップロードし、`microvm` という名前のクラスタ全体向けの `SandboxConfig` を適用します。`make install` では `--sandbox-classes=gvisor` が渡されるため、ここでアセットバケットを作成し、`atelet` に読み取りアクセス権を付与して、`microvm` の `SandboxConfig` をデプロイします。
   ```bash
   gcloud storage buckets create "gs://${BUCKET_NAME}-assets" --project "$PROJECT_ID" --location "$REGION" --uniform-bucket-level-access
   PROJECT_NUMBER="$(gcloud projects describe "$PROJECT_ID" --format='value(projectNumber)')"
   gcloud storage buckets add-iam-policy-binding "gs://${BUCKET_NAME}-assets" \
     --member="principal://iam.googleapis.com/projects/${PROJECT_NUMBER}/locations/global/workloadIdentityPools/${PROJECT_ID}.svc.id.goog/subject/ns/ate-system/sa/atelet" \
     --role="roles/storage.objectViewer" --condition=None
   (cd .workshop/substrate && GOWORK=off CLOUDSDK_STORAGE_PARALLEL_COMPOSITE_UPLOAD_ENABLED=False go run ./cmd/ate-setup deploy sandboxconfig --sandbox-classes=microvm --storage-bucket-name="$BUCKET_NAME")
   kubectl get sandboxconfigs
   ```
   `.workshop/substrate/manifests/ate-install/sandboxconfig-microvm.yaml.tmpl` の先頭にあるコメントで各フィールドが説明されています。
3. **microVM ワーカープールとテンプレートを作成する。** WorkerPool には Substrate の `ateworker-microvm` ワーカーイメージが必要です（`make install` では `ateworker-gvisor` のみがビルドされています）。`scripts/install-substrate.sh` が gVisor 版をビルドするのと同じ方法でビルドし、[`workerpool.yaml.tmpl`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/intro/optional/I-microvm/workerpool.yaml.tmpl)（モジュール 2 のプールに `sandboxClasses: [{name: microvm, configRef: {name: microvm}}]`、ノードプールのラベル、その Taint に対する Toleration を追加したもの）と [`template.yaml.tmpl`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/intro/optional/I-microvm/template.yaml.tmpl)（`workshop-agent-vm` に一致する `workerSelector` を持つ `agent-v3`）を適用します。
   ```bash
   export MICROVM_WORKER_IMAGE="$(cd .workshop/substrate && export GOWORK=off KO_DOCKER_REPO KO_DEFAULTPLATFORMS &&
     ver="$(git describe --tags --always --dirty)" &&
     ./hack/run-tool.sh ko build --base-import-paths "--ldflags=-X=go.ate.dev/substrate/internal/version.Version=$ver" ./cmd/ateworker-microvm)"
   scripts/render.sh optional/I-microvm/workerpool.yaml.tmpl | kubectl apply -f -
   kubectl -n workshop get pods -l workload=workshop-agent-vm -o wide     # Running on the microvm node
   scripts/render.sh optional/I-microvm/template.yaml.tmpl | kubectl ate create actor-template -f -
   kubectl ate get actor-template agent-vm-v1 -a workshop -o yaml | grep -A2 goldenTag   # repeat until set (~20s)
   ```
   `diff modules/04-make-it-an-agent/manifests/template.yaml.tmpl optional/I-microvm/template.yaml.tmpl` を実行すると変更点がすべて表示されます。`v0.6.0` 以降では、サンドボックスクラスは `ActorTemplate` ではなく `WorkerPool`（`sandboxClasses`）で選択されるため、`template.yaml.tmpl` は単に `workerSelector` 経由で microVM プールを選択するだけです。`.workshop/substrate/demos/counter/counter-microvm-template.yaml.tmpl` は Substrate 自身のリファレンスです。
4. `agent-vm-v1` 上に Actor を作成し、`buddy` と同じ外部通信（egress）ルールを設定してチャットを実行します。
   ```bash
   kubectl ate create actor vm1 --template=agent-vm-v1 -a workshop
   scripts/egress.sh apply modules/04-make-it-an-agent/manifests/egress-gateway.yaml --actor=vm1
   make forward-gateway
   curl -s localhost:8081/chat/vm1 -d '{"message":"Hi, my name is Sam."}'
   sleep 10; curl -s localhost:8081/chat/vm1 -d '{"message":"What is my name?"}'   # after an idle suspend
   ```
   その後、ワークショップダッシュボードでリストア時間の P95 とスナップショットサイズを gVisor の `agent-v3` と比較します（Substrate チェックアウト内の `docs/metrics/registry/metrics.yaml` に記載されているとおり、`ate.actor.restore.duration` と `atelet.snapshot.size` はどちらも `ate.template.name` を保持し、リストア時間にはサンドボックスクラスのメトリクス属性も含まれるため、ワークショップダッシュボードの「Actor restore P95 by template」タイルと「Snapshot image size P95 by template」タイルに両方が並んで表示されます）。Substrate 自身の「Snapshot Size & QPS」ダッシュボードは gVisor のメモリファイルである `file.name="pages.img"` でフィルタリングしているため、microVM のスナップショット（`memory-ranges`）はそこには表示されません。
5. 考察: より強力な VM 境界は、どのような場合にコールドスタートとセットアップの追加コストに見合うでしょうか？

同じランタイムをローカル（非 GKE）で実験する場合は、`.workshop/substrate/docs/dev/microvm-local.md` で Apple Silicon 上の Lima を使用した kind クラスタの手順を解説しています。

### オプションラボ J — 下り（egress）認証情報インジェクション (60–90 min)

> **クラスタへの影響:** Namespace スコープ（`workshop` および `workshop-secrets`）に加え、`ate-system` の `k8s-credential-provider-namespace-policy` `ConfigMap` への 1 行のエントリ追加のみ。他のワークショップと並行して安全に実行できます。

**目標:** Actor に認証情報を一切保持させることなく、認証が必要な外部 API を呼び出せるようにします。
`HttpRuleEffects.replace_headers` を使用すると、一致する `https` ルールによってプレースホルダーのリクエストヘッダーを `ate-secret://PROVIDER_CLASS/PROVIDER_NAME/TAIL` 参照（`api/ateapi/v1/ateapi.proto`、`CredentialHeader`）から取得した値に置き換えることができます。この値は、小さな gRPC サービスである **credential provider**（`api/credprovider/v1/credprovider.proto`）をリクエスト時に呼び出すことで解決されます。

> **`SUBSTRATE_REF`（v1.0.0）の Substrate チェックアウトに対してファクトチェック済み:** Substrate には組み込みの `k8s.io` プロバイダー（`cmd/credential-provider/kubernetes-secrets`）が同梱されており、マニフェストは `manifests/egress-credential-injection/`、ガイドは `docs/egress-credential-injection.md` にあります。これは `ate-secret://k8s.io/default/NAMESPACE/SECRET/KEY` を Kubernetes Secret から解決し、デフォルトでは拒否（deny-by-default）します。どの atespace がどのネームスペースを読み取れるかは ConfigMap（`k8s-credential-provider-namespace-policy`）に一覧表示されます。`v0.4.0` 以降では、egress ゲートウェイは常に MITM TLS 終端（`egress-mitm.ate.dev` CA）を有効にして実行され、`ate-setup deploy` には `--credential-provider`（`{"name":"k8s.io"}`、`{"enabled":false}`、またはカスタムの `{"class":…,"endpoint":…}`）が必要です。このワークショップの `make install` は `--credential-provider='{"name":"k8s.io"}'` を渡すため、`k8s-credential-provider`、その `NetworkPolicy`、およびそれに接続された `atenet-egress` が最初からデプロイされます。

**前提条件:**
- `ko`、および任意の HTTPS API 用の API キー。手順では `https://httpbin.org` を使用します。これには実際のキーは不要で、受け取ったヘッダーをそのままエコーバックするため、注入されたヘッダーを確認できます。

1. `docs/egress-credential-injection.md`、`api/credprovider/v1/credprovider.proto`（単一 RPC のプラグインコントラクト）、`cmd/credential-provider/kubernetes-secrets` にある `k8s.io` プロバイダー、および `manifests/egress-credential-injection/` 内のマニフェストを読みます。
2. **credential provider が実行中であることを確認する。** `make install` が `--credential-provider='{"name":"k8s.io"}'` を渡しているため、`k8s-credential-provider` と `atenet-egress` はすでにデプロイされ接続されています。
   ```bash
   kubectl -n ate-system rollout status deploy/k8s-credential-provider
   kubectl -n ate-system get networkpolicy k8s-credential-provider
   kubectl -n ate-system logs deploy/atenet-egress --all-containers | grep 'egress credential injection enabled'
   make forward-router   # step 5 sends requests through localhost:8080
   ```
   *（`ATE_CREDENTIAL_PROVIDER='{"enabled":false}'` を指定してクラスタをインストールした場合は、今すぐ次のコマンドで `k8s.io` を有効化してください: `(cd .workshop/substrate && GOWORK=off go run ./cmd/ate-setup deploy atenet --credential-provider='{"name":"k8s.io"}') && make patch-router && make forward-router`。）*
3. `workshop-secrets` ネームスペース内に `token` というキーを持つ `example-api` などの Secret に API キーを格納し、atespace `workshop` に `workshop-secrets` の読み取りを許可するエントリを `k8s-credential-provider-namespace-policy` に追加します。プロバイダーは起動時にのみポリシーを読み込むため、その後に再起動してください。
   ```bash
   kubectl create namespace workshop-secrets
   kubectl -n workshop-secrets create secret generic example-api --from-literal=token=my-demo-token
   kubectl -n ate-system edit configmap k8s-credential-provider-namespace-policy
   # Under data.namespace-policy.yaml, replace `policies: []` with:
   #   policies:
   #   - atespace: workshop
   #     allowedNamespaces: [workshop-secrets]
   kubectl -n ate-system rollout restart deploy/k8s-credential-provider
   kubectl -n ate-system rollout status deploy/k8s-credential-provider
   ```
   （デフォルトの `ConfigMap` は、`data.namespace-policy.yaml` の下に `policies: []` とコメントアウトされた `team-a` / `ns1` の例が含まれています。`policies: []` を上記のブロックに置き換えてください。）
4. `egress-gateway.yaml` を拡張し、`effects.replaceHeaders` を持つ `https` ルールを追加して、`Authorization` ヘッダー（`prefix: "Bearer "`）を `ate-secret://k8s.io/default/workshop-secrets/example-api/token` からの認証情報で置き換えるようにします。`effects` は `https` ルール内の `hostnames` の隣に記述します。完成版は [`egress-fetch.yaml`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/intro/optional/J-credential-injection/egress-fetch.yaml) にあります。
5. プレースホルダーの `Authorization: Bearer placeholder` ヘッダーを付けて API を呼び出す `/fetch` ルートを、エージェントのコピーに追加します（[`app/cmd/agent-fetch`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/intro/app/cmd/agent-fetch/main.go) が完成版です）。Actor はまた、egress ゲートウェイの MITM CA（`egress-mitm.ate.dev`）とパブリックルート CA（`system-roots.ate.dev`）の両方を信頼する必要があります。
   [`template.yaml.tmpl`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/intro/optional/J-credential-injection/template.yaml.tmpl) は、`agent-v3` に `trustBundle.names: [egress-mitm.ate.dev, system-roots.ate.dev]` と `SSL_CERT_FILE` を備えた `systemInfo` ボリュームを追加したものです（両方について Substrate の `docs/egress-trust-bundle.md` で説明されています）。
   ```bash
   export FETCH_IMAGE="$(cd app && ko build --base-import-paths ./cmd/agent-fetch)"
   scripts/render.sh optional/J-credential-injection/template.yaml.tmpl | kubectl ate create actor-template -f -
   kubectl ate get actor-template agent-fetch-v1 -a workshop                 # repeat until GOLDEN TAG is set (~20s)
   kubectl ate create actor fetch1 --template=agent-fetch-v1 -a workshop
   scripts/egress.sh apply optional/J-credential-injection/egress-fetch.yaml --actor=fetch1
   curl -s -H 'ate-target-actor: workshop/fetch1' 'localhost:8080/fetch?url=https://httpbin.org/headers'
   curl -s -H 'ate-target-actor: workshop/fetch1' 'localhost:8080/fetch?url=https://example.com/'   # egress denied
   ```
   httpbin の応答には、エージェントのプレースホルダーを置き換えた `"Authorization": "Bearer my-demo-token"` が表示されます。次に、Actor の所有者が見ることができる場所のどこにもキーが存在しないことを確認します。`kubectl ate get actor-template agent-fetch-v1 -a workshop -o yaml`、`kubectl ate get actor fetch1 -a workshop -o yaml`、`scripts/egress.sh get --actor=fetch1`、および Logs Explorer 内の Actor のログにはすべて `ate-secret://` URI のみが含まれます。キーを目にしたのはプロバイダーと egress ゲートウェイだけです。（1 つ注意点があります: httpbin はヘッダーを**エコーバック**するため、この呼び出しの後はキーが Actor のメモリ内および次の `SNAPSHOT_FIDELITY_MEMORY` スナップショット内に残ります。実際の API は認証情報をエコーバックしません。）
6. ゲートウェイパターン（モジュール 4: ゲートウェイがモデル認証情報を保持し、Actor は外部を一切呼び出さない）と比較してください。プロバイダーによって認証が注入される Actor egress ルールを使うべきケースと、呼び出し全体を常時稼働（always-on）層にとどめるべきケースは、それぞれどのような場合でしょうか？

#### クリーンアップ

```bash
kubectl ate delete actor fetch1 -a workshop
kubectl ate delete actor-template agent-fetch-v1 -a workshop
kubectl delete namespace workshop-secrets --ignore-not-found
```

### 完了後

オプションラボを終えたら、「まとめ」セクションの「クリーンアップ」手順を実行してください。
