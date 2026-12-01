# オプションラボ F — オブザーバビリティの詳細 (30 min)

> **クラスタへの影響:** 共有環境（リバート手順あり）。プロジェクトにアラートポリシーを作成し、2 台のワーカー上のすべての Actor（[ラボ A](../A-env/README.md) と共有している場合はラボ A の Actor も含む）を意図的にクラッシュさせ、プールを 7 分間飽和させます。ステップ 1 の最後にリバートループと `make idle-on` があるため、次へ進む前に必ず実行してください。

モジュール 6 の終了状態（`make catch-up MODULE=7`）から開始します。

> **`SUBSTRATE_REF` の Substrate チェックアウトに対してファクトチェック済み**（`docs/metrics/registry/metrics.yaml`、`internal/ateattr/ateattr.go`、`internal/ateworker/stats.go`）、および本リポジトリの `observability/dashboard.json` と `observability/queries.md` に対応しています。このラボの初期ドラフトからの修正点が 2 つあり、以下にインラインで記載しています。resume 操作のラベル値は `RESUME` ではなく小文字の `resume` です。また、Actor ごとのイベントに対するログベースの指標（ログベースメトリクス）のラベルには必ずテンプレート/プールを使用し、Actor 名は絶対に使用しないでください（ステップ 3 を参照）。

## 1. フリートがすでに出力している情報に対するアラート

これらのうち 2 つは `observability/queries.md` の定型クエリをそのまま利用しており、残りの 2 つは [モジュール 6](../../modules/06-observe/README.md) で監視すべきギャップとして学んだシグナルです。すなわち、クラッシュ（誰かが `kubectl ate revert actor` を実行するまで、Actor は直近のスナップショット以降のすべての状態を失います）と、準備完了（ready）なワーカー数が希望（desired）数に追いつかない WorkerPool です。

ポリシーファイルは（`workshop.env` の）`${CLUSTER_NAME}` と `${ATESPACE}` を使用するため、`gcloud` で読み込む前に `scripts/render.sh` で値を展開します。すべてのクエリは自分のクラスタに固定されています。1 つのプロジェクトに複数のクラスタがレポートを送信している場合（共有ワークショッププロジェクトや自分の 2 つ目のクラスタなど）、`cluster` フィルタがないアラートは他のクラスタの状態でも通知を飛ばしてしまいます。

```bash
source scripts/env.sh   # workshop.env into this shell (bash or zsh)
for f in alert-actor-crashes alert-workers-desired-vs-ready alert-resume-latency alert-router-503; do
  scripts/render.sh "optional/F-observability-deep-dive/$f.json" > "/tmp/$f.json"
  gcloud monitoring policies create --project "$PROJECT_ID" --policy-from-file="/tmp/$f.json"
done
```

- **`alert-actor-crashes.json`** は**ログベース**のアラートです。自身の Atespace における ateapi の `Actor crashed` レコードに一致し、インシデントに Actor 名を抽出するため、「何かがクラッシュした」だけでなく**どの** Actor がクラッシュしたかを把握できます。（なぜ `ate.actor.crashes` に対するメトリクスアラートにしないのでしょうか？このカウンタの系列は、あるテンプレートの Actor が初めてクラッシュした時点で 1 として生成され、`increase()` には 2 つのサンプルが必要なため、メトリクスアラートでは各テンプレートの最初のクラッシュを見逃します。モジュール 6 の「Crashes」クエリが代わりに累計を表示しているのはそのためであり、累計では**どの** Actor かが分かりません。ログレコードにはそのようなギャップがなく、メトリクスラベルではカーディナリティの問題になる Actor 名も、ログ内であれば問題ありません。）Actor をクラッシュさせてアラートをトリガーします。Actor 自身のコードを触らずに再現できる最も簡単な方法は、Actor が RUNNING 中にそのワーカー Pod を削除することです。
  ```bash
  curl -s localhost:8081/chat/swarm-05 -d '{"message":"Tell me a long story."}' >/dev/null &
  sleep 1; kubectl -n workshop delete pod -l workload=workshop-agent --wait=false
  kubectl ate get actors -a workshop | grep CRASHED
  ```
  それらのワーカー上で RUNNING 中だったすべての Actor がクラッシュします（[ラボ A](../A-env/README.md) を実施済みの場合は、その上の env の Actor も同様です）。Logs Explorer で手動検索する場合も同じレコードを指定します。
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
  （デフォルトの 180 秒の負荷では、5 分間の条件が完了する前に終了してしまいます。）すでに（この後にある）[ラボ G](../G-hpa-workerpool/README.md) を実施済みの場合は、その HPA が負荷に応じてプールを拡張し、エラーが 10% に達しない可能性があるため、先に HPA を削除し（`kubectl -n workshop delete hpa agents`）、後で再適用してください。

## 2. チャット成功率の SLO
Cloud Console → Monitoring → SLOs で、ゲートウェイに対するリクエストベースの SLO を作成します。
good = `workshop_chat_turns_total{outcome="ok", cluster="ate-cluster"}`、total = `workshop_chat_turns_total{cluster="ate-cluster"}`（`CLUSTER_NAME` が異なる場合は `ate-cluster` を置き換えてください）、ターゲット 99%、ローリング 1 日。
ステップ 1 の `IDLE_AFTER=0s` 実行中にエラーバジェットが消費される様子を確認してください。

## 3. ログベースの指標としての使用イベント — Actor ではなくテンプレート/プールでラベル付け
各ワーカーはポーリングティックごとに Actor ごとの `"Actor usage sampled"` ログ行を出力します（`internal/ateworker/stats.go`）。これには CPU、メモリ、および ID が含まれますが、メトリクス系列ではなく**ログとして**出力されます。これは特に Actor ID を含んでいる**ため**です。モジュール 6 では `ate.template.name` ラベル付きメトリクスについてこの点を説明しましたが、これらのイベントから独自のログベースの指標を構築する際も同じルールが適用されます。目視確認用のログフィルタには Actor ID を残しつつ、メトリクスラベルには絶対に昇格させないでください。

```bash
gcloud logging metrics create actor_usage_events --project "$PROJECT_ID" \
  --description="Actor usage samples, labeled only by template and pool (never actor — cardinality)" \
  --log-filter='resource.type="k8s_container" AND jsonPayload.msg="Actor usage sampled"'
```
メトリクスの設定画面（Logs Explorer → 新しい指標 →「指標に変換」パネル、または Metrics Explorer → 編集）で、`jsonPayload."ate.template.name"` と `jsonPayload."ate.workerpool.name"` のラベル抽出ツールを追加します（`jsonPayload."ate.actor.name"` は**追加しない**でください）。（`gcloud logging metrics create` にはラベル抽出ツール用のフラグがないため、この部分はコンソールで行います。`jsonPayload.` プレフィックスに注意してください。`ateworker` の使用サンプルと `ateapi` の `Actor state changed` レコードはどちらも `jsonPayload` 内に `ate.*` を保持します。）Metrics Explorer でテンプレート別にグループ化してチャート化すると、Actor ごとの時系列データを一切作成することなく、`make load` の下でどの**テンプレート**が最も多くの使用イベントを生成しているかを把握できます。

特定の 1 つの Actor の使用イベントを詳しく調べるには（メトリクスではなくログ検索であるため、カーディナリティ制限は適用されません）、Logs Explorer を直接使用します。
```
resource.type="k8s_container"
jsonPayload.msg="Actor usage sampled"
jsonPayload."ate.actor.name"="swarm-01"
```

## 4. ワークショップダッシュボードの拡張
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

## 5. トレース
`kubectl ate` はリクエスト時にトレースコンテキストを伝播しますが、自身のスパンはどこにもエクスポートしません。GKE マネージドコレクタ経由で OTLP を Cloud Trace にエクスポートするのは Substrate のサーバーサイドコンポーネント（ateapi、atenet-router、atelet）です。コマンドごとに `--trace` で有効にすると、生成されたトレース ID が出力されるため、Cloud Trace でその特定の呼び出しを見つけることができます。

```bash
kubectl ate --trace resume actor buddy -a workshop
# stderr: Tracing enabled. Trace ID: <32 hex chars>
```
（`buddy` がすでに RUNNING の場合は、実際に resume が発生するように先にサスペンドしてください: `kubectl ate suspend actor buddy -a workshop`。）

Cloud Trace → Trace Explorer を開き、出力されたトレース ID を「特定のトレースを検索」に貼り付けて、その 1 回の resume に対するスパンの内訳を確認します。ateapi のステップ（`step.AssignWorker`、`step.CallAteletRestore` など）、atelet のスナップショットのダウンロードと OCI の準備、そして `ateworker-gvisor` スパンが表示されます。最後のスパンには `ate.otlp.relay=relay` タグが付いています。ateworker は独自のネットワークを持たないサンドボックス内で動作するため、atelet が代わりに OTLP をリレーしています。データプレーンのトラフィック（ルータが実際のチャットリクエストを転送する処理）は 1% でサンプリングされるため、ランダムサンプルに resume が含まれるのを待つよりも、このコマンドごとのトレース ID を使う方が**特定の**呼び出しを確実に見つけられます。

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

## クリーンアップ
```bash
gcloud monitoring policies list --project "$PROJECT_ID" --filter='displayName~"^Workshop:"' \
  --format='value(name)' | xargs -r -n1 gcloud monitoring policies delete --project "$PROJECT_ID" --quiet
gcloud logging metrics delete actor_usage_events --project "$PROJECT_ID" --quiet
```

## 次へ
[モジュール 7 — まとめ](../../modules/07-wrap-up/README.md) に戻り、残りのオプションラボを確認してください。
