# 定型クエリ

これらを Prometheus UI（`make prometheus-ui` -> http://localhost:9090）または Cloud Console -> Monitoring -> Metrics Explorer -> PromQL に貼り付けてください。Substrate のメトリクス名とラベル名にはドットが含まれるため、**引用符で囲みます**（UTF-8 PromQL）。データポイントはアクションの 1〜3 分後に到着します。

すべてのクエリは、デフォルトの `CLUSTER_NAME` である `cluster="ate-cluster"` に固定されています。Managed Prometheus は**プロジェクト**単位であるため、これがないと、同じプロジェクトにレポートを送信している他のクラスタ（講師のクラスタや、自分自身の 2 つ目のクラスタ）も合算されてしまいます。自身の `CLUSTER_NAME` が異なる場合はマッチャーを変更してください。ダッシュボード（`make dashboards`）はあなたの `CLUSTER_NAME` を自動的に埋め込みます。
この目的のために手動で `kubectl port-forward` を実行しないでください。`make prometheus-ui`、`make forward-gateway`、および `make forward-router` が自動的に port-forward をセットアップ（および再利用）します。

## フリート（Substrate）

| 質問 | PromQL |
|---|---|
| どの状態（`idle`、`partial`、`at_capacity`、`unschedulable`）にワーカーが何台あるか？（すべての ateapi レプリカがプール全体を報告するため、`sum` ではなく `max` を取ります。ワークショップの Actor を 1 つ実行中のワーカーは、CPU ではなく Actor スロット基準のため `partial` になります） | `max by ("ate.worker.state") ({"ate.workerpool.workers", "ate.workerpool.name"="agents", cluster="ate-cluster"})` |
| 希望（desired）ワーカー数と準備完了（ready）ワーカー数 | `{"ate.workerpool.desired_workers", "ate.workerpool.name"="agents", cluster="ate-cluster"}` および `{"ate.workerpool.ready_workers", "ate.workerpool.name"="agents", cluster="ate-cluster"}` |
| 1 秒あたりのライフサイクル操作数 | `sum by ("ate.actor.operation.name") (rate({"ate.actor.lifecycle.operation.duration_count", cluster="ate-cluster"}[2m]))` |
| スケジューラは空きワーカーを見つけられたか？（`no_capacity` = キャパシティ枯渇） | `sum by ("ate.scheduler.outcome") (rate({"ate.scheduler.assignment.duration_count", cluster="ate-cluster"}[2m]))` |
| レジュームはどのくらい遅いか？（P95） | `histogram_quantile(0.95, sum by (le, "ate.actor.operation.name") (rate({"ate.actor.lifecycle.operation.duration_bucket", cluster="ate-cluster"}[5m])))` |
| テンプレート別のリストア時間 | `histogram_quantile(0.95, sum by (le, "ate.template.name") (rate({"ate.actor.restore.duration_bucket", cluster="ate-cluster"}[5m])))` |
| コールドスタートの時間はどこに費やされているか？（フェーズ別: download、oci_unpack、worker_restore など） | `histogram_quantile(0.95, sum by (le, "ate.snapshot.phase") (rate({"ate.actor.restore.duration_bucket", cluster="ate-cluster"}[5m])))` |
| サスペンドの時間はどこに費やされているか？（フェーズ別: worker_checkpoint、persist など） | `histogram_quantile(0.95, sum by (le, "ate.snapshot.phase") (rate({"ate.actor.checkpoint.duration_bucket", cluster="ate-cluster"}[5m])))` |
| イメージキャッシュのヒット率（ミスの場合はプルと展開のコストがかかる） | `sum(rate({"ate.imagecache.requests", "ate.imagecache.outcome"="hit", cluster="ate-cluster"}[10m])) / sum(rate({"ate.imagecache.requests", "ate.imagecache.outcome"=~"hit\|miss", cluster="ate-cluster"}[10m]))` |
| どのスナップショット種別がリストアされているか？（golden / latest / local） | `sum by ("ate.snapshot.kind") (rate({"ate.actor.restore.duration_count", cluster="ate-cluster"}[5m]))` |
| リクエストはウォーム状態の Actor にヒットしたか、それともレジュームをトリガーしたか？ | `sum by ("ate.router.resume") (rate({"atenet.router.route.duration_count", top_level_controller_name="atenet-router", cluster="ate-cluster"}[2m]))` |
| ルータのレイテンシ（ウォーム対レジューム） | `histogram_quantile(0.95, sum by (le, "ate.router.resume") (rate({"atenet.router.route.duration_bucket", top_level_controller_name="atenet-router", cluster="ate-cluster"}[5m])))` |
| 結果別のルータリクエスト数（ok、no_capacity、timeout など） | `sum by ("ate.router.outcome") (rate({"atenet.router.route.duration_count", top_level_controller_name="atenet-router", cluster="ate-cluster"}[2m]))` |
| テンプレート別のスナップショットイメージサイズ（ファイルを確認するには `"file.name"` に差し替え: gVisor の `pages.img`、microVM の `memory-ranges`） | `histogram_quantile(0.95, sum by (le, "ate.template.name") (rate({"atelet.snapshot.size_bucket", cluster="ate-cluster"}[10m])))` |
| テンプレート別の Actor CPU | `sum by ("ate.template.name") (rate({"ate.actor.stats.cpu.time", cluster="ate-cluster"}[5m]))` |
| テンプレート別の Actor メモリ（ワーキングセット） | `sum by ("ate.template.name") ({"ate.actor.stats.memory.working_set", cluster="ate-cluster"})` |
| これまでのクラッシュ数（段差の上昇 = 新しいクラッシュ） | `sum({"ate.actor.crashes", cluster="ate-cluster"}) or vector(0)`（健全なフリートでは「データなし」ではなく 0）。`increase()` ではなく累計を使用します。各テンプレートの系列は最初のクラッシュ時に 1 として生成され、`increase()` にはその前のサンプルが必要なため、まさに最初のクラッシュを見逃すためです。ateapi が再起動すると累計は元に戻ります |
| コントローラは処理に追いついているか？ | `max by ("controller") ({"workqueue_depth", cluster="ate-cluster"})` |
| ateapi の gRPC エラー | `sum by ("rpc.method") (rate({"rpc.server.call.duration_count", top_level_controller_name="ate-api-server", "rpc.response.status_code"!="OK", cluster="ate-cluster"}[5m]))` |

## アプリケーション（ゲートウェイ）

| 質問 | PromQL |
|---|---|
| 結果別のチャットターン数 | `sum by (outcome) (rate(workshop_chat_turns_total{cluster="ate-cluster"}[2m]))` |
| バックエンド別のモデルレイテンシ | `histogram_quantile(0.95, sum by (le, backend) (rate(workshop_model_request_duration_seconds_bucket{cluster="ate-cluster"}[5m])))` |
| 1 分あたりのトークン数 | `sum by (direction) (rate(workshop_model_tokens_total{cluster="ate-cluster"}[5m])) * 60` |
| 起動中（awake）対 追跡中（tracked）の Actor 数 | `max(workshop_actors_awake{cluster="ate-cluster"})` / `max(workshop_actors_tracked{cluster="ate-cluster"})` |
| アイドルサスペンド数 | `sum by (outcome) (increase(workshop_idle_suspends_total{cluster="ate-cluster"}[5m]))` |

## ログ（Cloud Console -> Logging -> Logs Explorer）

Substrate は Actor ID を 2 か所に書き込みます。**Actor の代理として**書き込むレコード（エージェントの stdout、ateworker の `Actor restoring` / `Actor checkpointing`）には、ラベルグループ `labels."ate.*"` に ID が含まれます。コンポーネントが Actor **に関して**書き込むレコード（ateapi の `Actor state changed` および `Actor crashed`、atelet の `Restore timing breakdown`、ateworker の `Actor usage sampled`）では、同じキーが `jsonPayload` 内にフラットに含まれます。1 つの Actor の全体像を検索するクエリには両方が必要です。

ワーカーやコンポーネントをまたいだ 1 つの Actor の履歴（古い順）:
```
resource.type="k8s_container"
resource.labels.cluster_name="ate-cluster"
(labels."ate.actor.name"="buddy" OR jsonPayload."ate.actor.name"="buddy")
```
Atespace 内のすべての状態変更（ateapi のレコード、これが信頼できる唯一の情報源）:
```
resource.type="k8s_container"
resource.labels.cluster_name="ate-cluster"
jsonPayload.msg="Actor state changed"
jsonPayload."ate.atespace"="workshop"
```
なぜその 1 回のレジュームが遅かったのか？（リストアごとに 1 レコード、すべてのフェーズを秒単位で記録）:
```
resource.type="k8s_container"
resource.labels.cluster_name="ate-cluster"
jsonPayload.msg="Restore timing breakdown"
jsonPayload."ate.actor.name"="buddy"
```
どの Actor がクラッシュしたか？（`ate.actor.crashes` メトリクスには Actor ID が含まれないため判別できません）:
```
resource.type="k8s_container"
resource.labels.cluster_name="ate-cluster"
jsonPayload."ate.actor.state"="crashed"
```
ateapi、atelet、ateworker にまたがる 1 つのリクエストのすべての処理。`kubectl ate --trace …` が出力する ID を使用します:
```
resource.type="k8s_container"
resource.labels.cluster_name="ate-cluster"
jsonPayload.trace_id="<32 hex chars>"
```
エージェント自身の stdout（`kubectl ate logs actor buddy -a workshop` がストリーミングする内容）:
```
resource.type="k8s_container"
resource.labels.cluster_name="ate-cluster"
resource.labels.namespace_name="workshop"
labels."ate.actor.name"="buddy"
```
