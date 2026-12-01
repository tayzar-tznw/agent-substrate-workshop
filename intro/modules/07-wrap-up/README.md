# まとめ (3 min)

このセクションのゴールは、これまで使用したプリミティブが実世界のエージェントシステムにどう対応づくかを振り返り、プラットフォームの現在の制限事項を確認し、クリーンアップまたはオプションラボへの進み方を案内することです。

## 構築したもの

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

**1 つ上のレイヤーへ: [`agent-substrate/env`](https://github.com/agent-substrate/env) と [`google/ax`](https://github.com/google/ax)。**
「Hello Actor」から「高密度集積とアイドル管理」まで、各 Substrate プリミティブがどのように機能するかを確認するために、テンプレート、`/data` 永続化、Readiness Probe、ルーティングヘッダー、モデルアクセスを手作業で設定しました。より高レベルのツールは、これらのパターンをパッケージ化して提供します。`agent-substrate/env`（[オプションラボ A](../../optional/A-env/README.md)）はサンドボックス化されたシェルとファイル API を組み込み MCP サーバー付きの Actor にラップし、**AX**（[オプションラボ B](../../optional/B-ax/README.md)）は `env` のゲスト gRPC サービス（`ax ssh`）を宣言的な `Task`、`Workspace`、`Model` コントロールプレーン（`ax apply -f`）の内部に組み込んでいます。

比較として、**agent-sandbox**（`kubernetes-sigs/agent-sandbox`）はエージェントセッションごとに 1 つの Pod を実行することで、Substrate 統合なしに同様のユースケースに対応します。その `SandboxTemplate` は `ActorTemplate` に、`SandboxWarmPool` は `WorkerPool` に対応しており、どちらのプロジェクトもサスペンドとレジュームが可能です。違いは、多数の Actor が少数の汎用ワーカーを共有し、サスペンドされた Actor がメモリとディスクのスナップショットからそのうちの任意のワーカー上にレジュームされる点です。完全な比較表については「アーキテクチャツアー」セクションを参照してください。

## 構築前に知っておくべき制限事項
- **atespace 内の認可はロールベース（`AccessPolicy`）です。** atespace に対して `editor` または `admin` が付与されたすべてのプリンシパルは、その atespace 内のすべての Actor を操作できます（Actor 単位の ACL はありません）。
- **`--token-file` を指定しない場合、`kubectl ate` は共有の `ate-client` ID として動作します。** インストーラはこれをグローバルオーナーに設定しています。Substrate の認可ガイドでは、開発用途以外でこの設定を維持しないよう推奨しています。共有インストール環境では、各自が自分自身として操作できるよう `--token-file` を渡してください。
- **`CRASHED` 状態の Actor には介入が必要です**（人間またはコントローラによる対応）: `resume` はクラッシュした Actor を拒否するため、レジュームする前に `kubectl ate revert actor X -a Y` を実行して最後のスナップショットの `SUSPENDED` 状態にロールバックするか、`kubectl ate delete actor X -a Y` で削除してください。
- **アイドル検知はアプリケーションの責務です**（「高密度集積とアイドル管理」を参照）。`WorkerPool` のサイジングも同様です（オプションラボ G を参照）。
- Substrate は現在 IPv4 のみをサポートしており、GPU はサポートせず、gVisor 下では Actor ごとに 1 つの `durableDir` をサポートしています。
- **Managed Prometheus は Actor を直接スクレイプしません。** Actor はサンドボックス内で共通の汎用ホスト名と IP アドレスを共有しているため、Prometheus のスクレイピングは常時稼働ティアで実行するか（「フリートのオブザーバビリティ」を参照）、Actor が `http` `EgressPolicy` ルール経由でコレクターに OTLP メトリクスをプッシュします（`docs/observability.md`）。Actor ごとの詳細はログに記録されます。
- テンプレートの環境変数はリテラル値であり、スナップショットに保存されます。シークレットはゲートウェイに保持するか、エグレス認証情報インジェクションを使用してください（オプションラボ J を参照）。
- Substrate は急速に進化しています。`SUBSTRATE_REF` を固定し、コントロールプレーンと合わせてワーカーイメージを再ビルドしてください。

## さらに進む: オプションラボ

オプションラボは、クラスタへの変更の大きさが小さい順に並んでいます。後のラボが前のラボに影響を与えないよう、順番に進めてください。
- **ラボ A〜E** は独自のネームスペースと Actor の範囲内に留まります。
- **ラボ F〜H** および **J** は共有のクラスタ全体のリソースを変更するため、次に進む前に各ラボのクリーンアップ手順を実行してください。
- **ラボ I** はネストされた仮想化（nested-virtualization）ノードプールとクラスタ全体の `SandboxConfig` を追加します。

| ラボ | 内容 | クラスタへの影響 |
|---|---|---|
| **[A — `agent-substrate/env` によるエージェント環境](../../optional/A-env/README.md)**（ここから開始） | クラスタに `ate-env` をインストールし、CLI と MCP 経由でサンドボックス化されたシェルを操作します。 | `ate-env` ネームスペース、atespace、および `WorkerPool` を追加 |
| **[B — `google/ax` による宣言的なタスクとワークスペース](../../optional/B-ax/README.md)** | AX コントロールプレーン（`ax-server`）をデプロイし、`Workspace` と `Task` マニフェストを適用して、作成される Substrate レコードを検査し、`ax ssh` でシェルを開きます。 | `ax-system` ネームスペース、`ax-workshop` atespace、および `ax-workers` `WorkerPool` を追加 |
| [C — 何がアイドルと見なされるか？](../../optional/C-what-counts-as-idle/README.md) | ビジーな Actor を起き続けさせるハートビートを使って、バックグラウンド処理とアイドルサスペンドを連携させます。 | あなたのエージェントを使用し、新しいテンプレートを 1 つ追加 |
| [D — タグ、クローン、リバート](../../optional/D-tags-clone-revert/README.md) | Actor のスナップショットにタグを付け、新しい Actor にクローンし、状態をリバートします。 | あなたの Actor を使用し、アイドルサスペンドのオン・オフを切り替え |
| [E — 独自の gRPC クライアント](../../optional/E-grpc-client/README.md) | Go から `ateapi` を直接呼び出します。 | あなたの Actor を使用 |
| [F — オブザーバビリティ深掘り](../../optional/F-observability-deep-dive/README.md) | アラート、SLO、トレーシング、および Actor ごとのドリルダウンダッシュボードを設定します。 | プロジェクトのアラートポリシーを作成し、2 台のワーカー上で意図的に Actor をクラッシュさせ、プールを飽和させる |
| [G — WorkerPool のオートスケール](../../optional/G-hpa-workerpool/README.md) | ワーカー需要に基づく HorizontalPodAutoscaler を設定します。 | クラスタの `external.metrics.k8s.io` API を専有するため、ラボ H の前にクリーンアップが必要 |
| [H — 50:20 の agent-swarm](../../optional/H-agent-swarm/README.md) | リファレンスのマルチエージェントデモをデプロイします。 | `external.metrics.k8s.io` API を専有し、ルーターフラグにパッチを適用し、約 11.5 GiB のメモリを要求するため、完了後にクリーンアップが必要 |
| [I — microVM サンドボックスクラス](../../optional/I-microvm/README.md) | gVisor の代わりにハードウェア仮想化された microVM 分離で Actor を実行します。 | taint 付きのネストされた仮想化ノードプールとクラスタ全体の `SandboxConfig` を追加（追加のノードコストが発生） |
| [J — エグレス認証情報インジェクション](../../optional/J-credential-injection/README.md) | Actor に認証情報を公開せずにエグレスプロキシが認証情報を注入できるよう `ate-secret://` ルールを使用します。 | `workshop-secrets` ネームスペースを追加し、`k8s-credential-provider-namespace-policy` で `workshop` のアクセスを許可 |

### クリーンアップ
このワークショップ専用に作成したプロジェクトであれば、プロジェクトごと削除するのが最も簡単で完全なクリーンアップ方法です。そうでない場合は以下を実行してください。
```bash
make teardown          # deletes workshop resources; keeps the cluster, bucket, and Artifact Registry repository
YES=1 scripts/teardown.sh --all   # also deletes the bucket, Artifact Registry repository, IAM bindings, and snapshot transfer service account
make delete-cluster    # deletes the cluster's PersistentVolumeClaims (and their disks) first, then deletes the cluster
```
インストラクター主導のイベントでは、インストラクターがプロビジョニングしたクラスタを削除する前に確認してください。
