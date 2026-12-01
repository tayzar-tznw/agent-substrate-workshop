# アーキテクチャツアー (10 min)

このセクションのゴールは、Agent Substrate を使用する前に、各パーツが何をするのかを学ぶことです。インストールが完了するのを待ちながら（`make install-status`）、稼働中のシステムを検査します。

## なぜエージェントごとに Pod を立てないのか？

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
> Substrate は**ランタイムとサンドボックス**のレイヤーです。内部で何が動いているかを気にすることなく、共有ワーカー全体で Actor プロセスの分離、スナップショット、ルーティング、およびサスペンド／レジュームを行います。**AX（Agent eXecutor）** は、Substrate の上に構築された、より高レベルの `kubectl` スタイルの**コントロールプレーン**（`ax.io/v1alpha1`）です。`Workspace`（Git リポジトリ、ファイル、MCP サーバー、スキル）、`Task`（イメージ、コマンド、リソース）、および `Model` を宣言すると、AX がそれらを「Hello Actor」から「高密度集積とアイドル管理」までであなたが手作業で構築する Substrate の `ActorTemplate` と `Actor` レコードにコンパイルします（[オプションラボ B](../../optional/B-ax/README.md) ではこのクラスタ上で AX を実行します）。

## コンポーネントの構成

![アーキテクチャ図](../img/01-architecture.svg)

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

## 周囲を確認する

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

## 何が起きたのか
- コントロールプレーン（`ateapi`、`atecontroller`、Postgres）、データプレーン（各ワーカー内の `atelet`、ルーター、エグレスプロキシ）、および ID 基盤（`podcertcontroller`、`ClusterTrustBundle`）を検査しました。
- ワーカーイメージはコントロールプレーンと**同じビルド**から生成されている必要があります。インストールスクリプトはこのイメージを `.workshop/worker-image` に記録し、あなたの `WorkerPool` のバージョンが常に同期されるようにします。

## チェックポイント
```bash
make verify MODULE=1
```
**行き詰まったら:** `make catch-up MODULE=2` を実行してください。

次へ: [Hello Actor](../02-hello-actor/README.md)
