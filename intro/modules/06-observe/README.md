# フリートのオブザーバビリティ (12 min)

このセクションのゴールは、「自分のフリートは今何をしているのか？」という問いに、ライブの PromQL クエリ、Google Cloud コンソールのダッシュボード、および Actor ごとのログという 3 つの方法で答えられるようにすることです。Substrate 組み込みのテレメトリとアプリケーション自身のメトリクスの両方を使用します。

![オブザーバビリティのフロー](../img/06-observe.svg)

2 つのメトリクスソースが単一のストアに流れ込みます。
- **Substrate** は GKE のマネージドコレクター経由で OpenTelemetry メトリクスをエクスポートします。メトリクス名にドットが含まれているため（例: `ate.workerpool.workers`）、PromQL クエリでは中括弧と引用符で囲みます: `{"ate.workerpool.workers"}`。
- **あなたのゲートウェイ**は `/metrics` で Prometheus メトリクスを公開しています。`PodMonitoring` リソースが Google Cloud Managed Service for Prometheus にそのエンドポイントをスクレイプするよう指示します。

どちらのソースも Cloud Monitoring に書き込まれるため、PromQL を使用して一緒にクエリできます。

## 手順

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
3. **Prometheus UI でクエリを実行する**（`http://localhost:9090` → **Graph**、または Cloud Shell のウェブプレビュー `:9090`）。その他のクエリは [observability/queries.md](../../observability/queries.md) にあります。以下の各クエリをコピーして実行してください（`workshop.env` の `CLUSTER_NAME` が `ate-cluster` でない場合は、一致するように `cluster="ate-cluster"` を置き換えてください）。
   - **ビジー状態とアイドル状態のワーカーはそれぞれ何台あるか？** `max by ("ate.worker.state") ({"ate.workerpool.workers", "ate.workerpool.name"="agents", cluster="ate-cluster"})`
     （各 `ateapi` レプリカがプール全体を報告するため、`sum` ではなく `max` を使用します。）この状態は CPU 使用率ではなく Actor スロット（デフォルト `1000` のうちの `1`）をカウントしているため、ビジー状態のワーカーは `at_capacity` ではなく `partial` として表示されます。
   - **ルーターはサスペンドされた Actor をどれくらいの頻度でレジュームしたか？** `sum by ("ate.router.resume") (rate({"atenet.router.route.duration_count", top_level_controller_name="atenet-router", cluster="ate-cluster"}[2m]))`
   - **レジュームにはどのくらい時間がかかっているか？** `histogram_quantile(0.95, sum by (le, "ate.actor.operation.name") (rate({"ate.actor.lifecycle.operation.duration_bucket", cluster="ate-cluster"}[5m])))`
   - **チャットターンの結果とアクティブな Actor 数はどうなっているか？** `sum by (outcome) (rate(workshop_chat_turns_total{cluster="ate-cluster"}[2m]))` および `max(workshop_actors_awake{cluster="ate-cluster"})`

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
   Deployment が削除された Pod を置き換え、`buddy` は別のワーカー Pod 上で起動します。ログストリームには `Actor is currently running on pod …` が 2 つの異なる Pod 名で 2 回出力され、そのままストリーミングが続きます。`Actor restoring` および `Actor restored` のログエントリには、CLI が出力したトレース ID と一致する `trace_id` フィールドが含まれています。

7. **ログエクスプローラで Actor の履歴を表示する。** `kubectl ate logs` は現在その Actor をホストしている Pod からのログのみをストリーミングします。Pod をまたいだ完全な履歴を表示するには、Google Cloud コンソールでログエクスプローラを開き、次のクエリを実行してください（`CLUSTER_NAME` が異なる場合は `ate-cluster` を置き換えてください）。
   ```
   resource.type="k8s_container"
   resource.labels.cluster_name="ate-cluster"
   (labels."ate.actor.name"="buddy" OR jsonPayload."ate.actor.name"="buddy")
   ```
   このクエリは、3 つのコンポーネントと 2 つのワーカーをまたぐ単一のタイムライン（`ateworker` の `Actor restoring`、`atelet` の `Restore timing breakdown`、`ateapi` の `Actor state changed`（`resuming`、`running`、`suspended`）、およびエージェント自身のログ行）を返します。`OR` フィルタの両方の条件を含めてください。`ateapi` と `atelet` は Actor ID を `labels` ではなく `jsonPayload` に書き込むため、`labels` のみでフィルタすると状態遷移を見逃してしまいます。

8. **トレース ID で 1 つのリクエストを追跡する。** ログエクスプローラで、ステップ 6 の `--trace` resume コマンドで取得したトレース ID を使って、フィルタを `jsonPayload.trace_id="YOUR_TRACE_ID"` に置き換えます。このクエリは、`ateapi`、`atelet`、`ateworker` をまたぐその単一のリクエストを抽出します。同じ ID を **Cloud Trace** → **Trace Explorer** に貼り付けると、リクエストをスパンのウォーターフォールとして検査できます。

## 何が起きたのか
- Substrate のテレメトリは**プラットフォーム**（ワーカー、ライフサイクル操作、ルーティング、スナップショット）を記述します。ゲートウェイのメトリクスは**アプリケーション**（チャットターン、モデルレイテンシ、トークン使用量、アイドルポリシー）を記述します。フリートの運用にはその両方が必要です。
- すべてのダッシュボードウィジェットは `observability/dashboard.json` で定義された PromQL クエリを使用しており、アラートポリシーでも再利用できます。
- `make dashboards` はべき等です。JSON ファイルを編集してコマンドを再実行すると、ダッシュボードが更新されます。
- **Managed Prometheus は Actor を直接スクレイプしません。** Actor はサンドボックス内で共通の汎用ホスト名と IP アドレスを共有しているため、Actor から OTLP メトリクスを直接プッシュするには OpenTelemetry コレクター用の `http` `EgressPolicy` ルールが必要になります（`docs/observability.md`）。代わりに、このセクションのアプリケーションレベルのメトリクスはすべて常時稼働のゲートウェイから取得し、Actor ごとの詳細は Cloud Logging（ステップ 7）に集約しています。
- メトリクスは Actor ごとに別々の時系列が作成されるのを避けるため Actor ID を省略しています。ログとトレースには Actor ID が含まれており、`trace_id` がそれらを相互に結びつけます。CLI が ID を出力し、そのリクエストに対するすべての Substrate ログエントリにその ID が含まれ、Cloud Trace がエンドツーエンドのスパンを可視化します。

## チェックポイント
```bash
make verify MODULE=6
```
**行き詰まったら:** `make catch-up MODULE=7` を実行してください。

次へ: [まとめ](../07-wrap-up/README.md)
