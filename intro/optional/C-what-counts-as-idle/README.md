# オプションラボ C — 何がアイドルとみなされるのか? (20 分)

> **クラスタへの影響:** Namespace スコープ。エージェントを変更し、テンプレート `agent-v4` を追加します。ゲートウェイと他の Actor は変更されません。

**目標:** 処理中のリクエストがない状態で実行されるワークロードに対してアイドルサスペンドが何をするかを確認し、Actor がゲートウェイに「ビジーである」ことを伝えることで問題を修正します。

**必要な状態:** モジュール 5 の終了状態: `IDLE_AFTER=3s` のゲートウェイ、スウォーム、およびその egress ポリシー（`make catch-up MODULE=6` でその状態にできます）。`make forward-gateway` を実行したままにしてください（localhost:8081）。

モジュール 5 のステップ 7 では、ゲートウェイをバイパスしたリクエストが凍結されました。このラボではゲートウェイを経由しますが、処理がリクエストの寿命を超えて続きます。

## 1. バックグラウンドジョブが凍結される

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

## 2. ゲートウェイにビジーであることを伝える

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

## 3. ジョブをもう一度実行する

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

## 何が起きたのか
- **アイドルとは「自分の知る限り何も動いていない」という意味です。** ゲートウェイはリクエストを把握しており、今回の変更でハートビートも把握するようになりました。それ以外のサンドボックス内の処理（バックグラウンドジョブ、タイマー、キューコンシューマーなど）は、すべて一緒に凍結されます。
- **起きている状態はサンドボックス全体に対して適用されます。** ハートビートは、それを送信したジョブだけでなくサンドボックス全体を実行状態に保ちます。凍結されていた他の処理もすべて実行できるようになります。
- **判定する側がコールバックを渡します。** Actor は自分自身に名前を付けられないため、通信相手を知っているゲートウェイが URL に名前を埋め込みます。
- **ハートビートは密度と正確性のトレードオフです。** 毎秒チェックされる 3 秒の `IDLE_AFTER` に対しては、毎秒 1 回のハートビートであれば安全です。それより間隔が長いと、ハートビートの合間にジョブが凍結してしまいます。

## 考えてみよう
- ハングしたジョブはハートビートを送り続けるため、その Actor は決してスリープしません。ジョブが Actor を起こし続けられる時間に上限を設けるか、ジョブが進捗している間だけハートビートを送るようにしましょう。
- `/busy` には認証がありません。ゲートウェイに到達できるものなら何でも、任意の Actor を起こし続けることができます。実際のシステムでは、ジョブごとに `Busy-URL` に署名するか、名前が一致する Actor からのハートビートのみを受け付けるようにします。
- ゲートウェイが 3 秒待つのをやめて、ジョブ側から「完了した」と通知することはできるでしょうか? それができたらどのように活用できるでしょうか?

## クリーンアップ
```bash
kubectl ate delete actor cruncher -a workshop
scripts/egress.sh delete --actor=cruncher
kubectl ate delete actor-template agent-v4 -a workshop
```
`Heartbeat: true` はそのままにしておいても元に戻しても構いません。いずれにしても `agent-v3` のゴールデンスナップショットは変わりません。

## 次へ

他のオプションラボについて[モジュール 7 — まとめ](../../modules/07-wrap-up/README.md)に戻ってください。
