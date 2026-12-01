# 信頼できないコードをセキュアなランタイムで実行: Kubernetes 上の Agent Substrate

## はじめに

このワークショップでは、事前ウォームアップ済みの GKE クラスタと Agent Substrate コントロールプレーンから始めて、[Agent Substrate](https://github.com/agent-substrate/substrate) 上で独自の AI エージェントフリートを構築および運用します。エージェントはその生涯の大半を応答待ちに費やすため、Substrate はエージェントを *Actor*（メモリを保持したまま Cloud Storage にサスペンドし、任意のワーカー上でレジュームできるサンドボックス化されたプロセス）として実行します。

このラボを開始した際、Terraform が 2 台の `n1-standard-4` ノードを備えた GKE クラスタ（`ate-cluster`）を作成し、Cloud Storage、Artifact Registry、Workload Identity バインディング、および Cloud Monitoring ダッシュボードをプロビジョニングし、Postgres 用の 500 GiB 永続ディスクとともに `ate-system` に Agent Substrate（`v1.0.0`）をインストールしました。Cloud Shell では、事前ビルド済みの CLI ツールと `.workshop/` インストールメタデータを展開し、インストール済みの `ate.dev` CRD とコントロールプレーンを探索したうえで、ハンズオンセクションを通じてエージェントフリートを構築および運用します。

- Cloud Shell を事前ウォームアップ済みの GKE クラスタに接続し、Agent Substrate コントロールプレーンと `ate.dev` CRD を探索します。
- Go エージェントをビルドし、Substrate の **Actor** として実行し、`MEMORY` および `VOLUMES` スナップショット忠実度を使ってワーカー間でサスペンドとレジュームを行います。
- 常時稼働のゲートウェイを介してエージェントをモデル（Gemini platform 上の Gemini）に接続し、その下り（egress）通信をロックダウンします。
- リクエストパーキングとアイドルサスペンドを用いて 2 台のワーカー上で 20 個のエージェントを実行し、Prometheus と Google Cloud コンソールのダッシュボードでフリートを監視します。

### 前提条件
- Kubernetes に関する基本的な知識。Substrate に関する事前知識は不要です。

## セットアップ

ラボの開始時に、Terraform がクラスタと Agent Substrate のインストールを事前ウォームアップしているため、「アーキテクチャツアー」でコントロールプレーンを検査し、「Hello Actor」で最初の Actor を構築できます。

- <ql-variable key="project_0.default_zone" placeHolder="ZONE"></ql-variable> 内の `ate-cluster` という名前のゾーン GKE クラスタ（Rapid チャンネルの GKE 1.37、2 台の `n1-standard-4` ノード、Workload Identity、マネージド OpenTelemetry、Managed Service for Prometheus、および 48 時間のメンテナンス除外設定）。
- Cloud Storage スナップショットバケット（`<ql-variable key="project_0.project_id" placeHolder="PROJECT_ID"></ql-variable>-ate`）、Artifact Registry Docker リポジトリ（`workshop`）、Workload Identity バインディング、および 4 つすべての Cloud Monitoring ダッシュボード。
- `ate-system` 内の Agent Substrate `v1.0.0`（60 秒のルーターパーク済みリクエスト予算、120 秒のシャットダウン猶予期間、およびポート 80 上の HTTP ブリッジをパッチ適用済み、かつ一致するワーカーイメージをクラスタノードに事前プル済み）。
- Cloud Storage にパッケージ化された事前ビルド済み Linux ツール（`kubectl-ate`、`ko`、`egressctl`）および `.workshop/` インストールメタデータ（`.workshop/worker-image` および `.workshop/install-complete`）。

このセクションでは、Cloud Shell でワークショップリポジトリをクローンし、`workshop.env` を設定し、事前ウォームアップ済みのツールとインストールメタデータを展開して、「アーキテクチャツアー」でクラスタを探索し「Hello Actor」で最初の Actor を実行する準備ができていることを検証します。

### 手順

1. **Cloud Shell をアクティブにする。** Google Cloud コンソールを開き、右上のツールバーにある **Cloud Shell をアクティブにする**（Activate Cloud Shell）をクリックして Cloud Shell（ブラウザ内の独立した VM）を起動し、このラボのすべてのコマンドをそこから実行します。
2. **ワークショップリポジトリをクローンする。** リポジトリをクローンし、`intro/` ワークショップディレクトリに移動します。
   ```bash
   git clone https://github.com/GoogleCloudPlatform/agent-substrate-workshop
   cd agent-substrate-workshop/intro
   ```
3. **環境変数とクラスタ認証情報を設定する。** `workshop.env` にプロジェクト ID、リージョン、クラスタゾーンを設定し、`ate-cluster` 用の `kubectl` 認証情報を取得して、Artifact Registry 用の Docker 認証を設定します。
   <ql-code-block language="bash" templated noWrap>
   cp workshop.env.example workshop.env
   sed -i \
     -e 's|^PROJECT_ID=.*|PROJECT_ID={{{project_0.project_id | "PROJECT_ID"}}}|' \
     -e 's|^REGION=.*|REGION={{{project_0.default_region | "REGION"}}}|' \
     -e 's|^CLUSTER_LOCATION=.*|CLUSTER_LOCATION={{{project_0.default_zone | "ZONE"}}}|' \
     workshop.env
   gcloud container clusters get-credentials ate-cluster \
     --zone {{{project_0.default_zone | "ZONE"}}} \
     --project {{{project_0.project_id | "PROJECT_ID"}}}
   gcloud auth configure-docker {{{project_0.default_region | "REGION"}}}-docker.pkg.dev --quiet
   </ql-code-block>
4. **事前ウォームアップ済みのツールと状態を展開する。** 事前ウォームアップ済みの `bin/` バイナリ（`kubectl-ate`、`ko`、`egressctl`）と `.workshop/` インストールメタデータを Cloud Storage からダウンロードし、`$PWD/bin` をシェルの `PATH` に追加して、`kubectl ate` プラグインを検証します。
   <ql-code-block language="bash" templated noWrap>
   gcloud storage cp gs://{{{project_0.project_id | "PROJECT_ID"}}}-ate/.prewarm/workshop-prewarm.tar.gz /tmp/workshop-prewarm.tar.gz
   tar -xzf /tmp/workshop-prewarm.tar.gz
   rm -f /tmp/workshop-prewarm.tar.gz
   export PATH="$PWD/bin:$PATH"
   echo 'export PATH="'"$PWD"'/bin:$PATH"' >> ~/.bashrc
   kubectl ate --help
   </ql-code-block>
   後で Cloud Shell が再接続された場合や新しいタブを開いた場合は、`agent-substrate-workshop/intro` に `cd` して `source scripts/env.sh` を実行すると、`workshop.env` が読み込まれ `bin/` が確実に `PATH` に含まれます。
5. **事前チェック（preflight）を実行する。** ローカルツール、クラスタ設定、Workload Identity、およびマネージド OpenTelemetry を検証します。
   ```bash
   make preflight
   ```
   Cloud Shell のデフォルトの Go バージョンが古い場合、`app/` 内で最初に `go` を呼び出した際に Go 1.27 ツールチェーンが自動的にダウンロードされることがあります。

### 何が起きたのか
- `workshop.env` はワークショップのスクリプトが事前ウォームアップ済みのクラスタ、バケット、Artifact Registry リポジトリを参照するように設定します。
- `workshop-prewarm.tar.gz` を展開すると、`bin/kubectl-ate`、`bin/ko`、`bin/egressctl` とともに `.workshop/worker-image` および `.workshop/install-complete` がインストールされます。一方で `app/cmd/agent/main.go` は「Hello Actor」のために未変更のまま残されます。

### チェックポイント
```bash
make verify MODULE=0
```

**行き詰まったら:** `make catch-up MODULE=1` を実行してこれらすべての手順をフォアグラウンドで実行し、[トラブルシューティング](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/intro/instructor/troubleshooting.md)を参照してください。

## アーキテクチャツアー

このセクションのゴールは、Agent Substrate の各パーツが何をするのかを学び、`ate-system` 内の事前ウォームアップ済みシステムを検査することです。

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
> Substrate は**ランタイムとサンドボックス**のレイヤーです。内部で何が動いているかを気にすることなく、共有ワーカー全体で Actor プロセスの分離、スナップショット、ルーティング、およびサスペンド／レジュームを行います。**AX（Agent eXecutor）** は、Substrate の上に構築された、より高レベルの `kubectl` スタイルの**コントロールプレーン**（`ax.io/v1alpha1`）です。`Workspace`（Git リポジトリ、ファイル、MCP サーバー、スキル）、`Task`（イメージ、コマンド、リソース）、および `Model` を宣言すると、AX がそれらを「Hello Actor」から「高密度集積とアイドル管理」までであなたが手作業で構築する Substrate の `ActorTemplate` と `Actor` レコードにコンパイルします。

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
| **k8s-credential-provider** | `https` の `EgressPolicy` ルールがヘッダーを注入する際、`atenet-egress` のために Kubernetes Secret から `ate-secret://k8s.io/…` 参照を解決します。特定のネームスペースを許可するまでデフォルトでアクセスを拒否します。 |
| **podcertcontroller** | Actor とコンポーネントが暗号学的 ID を持てるように証明書を発行します。クライアントは `ClusterTrustBundle` を通じて `ateapi` を信頼します。 |
| **ate-idp-server** | 証明書利用者（relying party）が Actor の JWT を検証するために使用する公開 OIDC ディスカバリドキュメントと JWKS を配信します。 |

**CRD とレコードの対比**

| Kubernetes CRD (`kubectl get`) | Substrate レコード (`kubectl ate get`) |
|---|---|
| WorkerPool, SandboxConfig, CSIDriverConfig | Atespace, ActorTemplate, Actor, Worker, Tag |

`EgressPolicy` も Substrate レコードであり、Actor ごとに 1 つのポリシーが存在します（`kubectl ate get egress-policy NAME -a workshop`）。「エージェント化する」セクションでは、セットアップで展開したワークショップの `egressctl` ツールを使ってポリシーを適用します。このツールを使うと、1 つのポリシーファイルをすべての Actor に一度に適用できます。

**atespace** はレコードに対する Substrate のテナンシー境界であり、Kubernetes の namespace に似ていますが Actor 向けのものです。Kubernetes の namespace とは別物です。あなたの `WorkerPool` は Kubernetes namespace `workshop` にあり、あなたの Actor は atespace `workshop` に存在します。

### 周囲を確認する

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

ラボの起動時に、Terraform がすでに `atenet-router` に対して 60 秒のパーク済みリクエスト予算、120 秒のシャットダウン猶予期間、およびポート 80 上の HTTP ブリッジをパッチ適用しています。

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
- **アイドル検知はアプリケーションの責務です。** 何が「アイドル」を意味するかを知っているのはあなたのアプリケーションだけだからです。すべてのトラフィックを観測するゲートウェイやフロントドアは、それを実装する自然な場所です。本番システムでは `WorkerPool` 自体もオートスケールします。
- **早めにサスペンドする。** ワークショップのリファレンスクラスタ（2 台の `c3-standard-4` ノード）では、スナップショットは約 1 MB（P95 は約 4 MB）です。サスペンドには約 0.4 秒、復元には約 0.25 秒かかります。スナップショットあたりの 5 回の Cloud Storage 書き込みコストは約 $0.000025 であるのに対し、`c3-standard-4` ワーカーのコストは 1 秒あたり約 $0.00006 です。数秒以上アイドル状態が続く Actor はサスペンドした方が安価であり、このワークショップで `IDLE_AFTER` を `3s` に設定しているのはそのためです。主なトレードオフは、次のリクエストが復元を待つ頻度をどの程度許容するかです。
- **アイドルとは「追跡対象の処理が実行されていないこと」を意味します。** Actor をサスペンドすると、ゲートウェイをバイパスしたバックグラウンド処理（ステップ 7）も含め、サンドボックス内のすべてが凍結されます。

### チェックポイント
```bash
make verify MODULE=5
```
**行き詰まったら:** `make catch-up MODULE=6` を実行してください。

## フリートのオブザーバビリティ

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

このセクションのゴールは、これまで使用したプリミティブが実世界のエージェントシステムにどう対応づくかを振り返り、プラットフォームの現在の制限事項を確認することです。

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
`agent-substrate/env` はサンドボックス化されたシェルとファイル API を組み込み MCP サーバー付きの Actor にラップし、**AX** は `env` のゲスト gRPC サービス（`ax ssh`）を宣言的な `Task`、`Workspace`、`Model` コントロールプレーン（`ax apply -f`）の内部に組み込んでいます。

比較として、**agent-sandbox**（`kubernetes-sigs/agent-sandbox`）はエージェントセッションごとに 1 つの Pod を実行することで、Substrate 統合なしに同様のユースケースに対応します。その `SandboxTemplate` は `ActorTemplate` に、`SandboxWarmPool` は `WorkerPool` に対応しており、どちらのプロジェクトもサスペンドとレジュームが可能です。違いは、多数の Actor が少数の汎用ワーカーを共有し、サスペンドされた Actor がメモリとディスクのスナップショットからそのうちの任意のワーカー上にレジュームされる点です。完全な比較表については「アーキテクチャツアー」セクションを参照してください。

### 構築前に知っておくべき制限事項
- **atespace 内の認可はロールベース（`AccessPolicy`）です。** atespace に対して `editor` または `admin` が付与されたすべてのプリンシパルは、その atespace 内のすべての Actor を操作できます（Actor 単位の ACL はありません）。
- **`--token-file` を指定しない場合、`kubectl ate` は共有の `ate-client` ID として動作します。** インストーラはこれをグローバルオーナーに設定しています。
  Substrate の認可ガイドでは、開発用途以外でこの設定を維持しないよう推奨しています。共有インストール環境では、各自が自分自身として操作できるよう `--token-file` を渡してください。
- **`CRASHED` 状態の Actor には介入が必要です**（人間またはコントローラによる対応）: `resume` はクラッシュした Actor を拒否するため、レジュームする前に `kubectl ate revert actor X -a Y` を実行して最後のスナップショットの `SUSPENDED` 状態にロールバックするか、`kubectl ate delete actor X -a Y` で削除してください。
- **アイドル検知はアプリケーションの責務です**（「高密度集積とアイドル管理」を参照）。`WorkerPool` のサイジングも同様です。
- Substrate は現在 IPv4 のみをサポートしており、GPU はサポートせず、gVisor 下では Actor ごとに 1 つの `durableDir` をサポートしています。
- **Managed Prometheus は Actor を直接スクレイプしません。** Actor はサンドボックス内で共通の汎用ホスト名と IP アドレスを共有しているため、Prometheus のスクレイピングは常時稼働ティアで実行するか（「フリートのオブザーバビリティ」を参照）、Actor が `http` `EgressPolicy` ルール経由でコレクターに OTLP メトリクスをプッシュします（`docs/observability.md`）。Actor ごとの詳細はログに記録されます。
- テンプレートの環境変数はリテラル値であり、スナップショットに保存されます。シークレットはゲートウェイに保持するか、エグレス認証情報インジェクションを使用してください。
- Substrate は急速に進化しています。`SUBSTRATE_REF` を固定し、コントロールプレーンと合わせてワーカーイメージを再ビルドしてください。
