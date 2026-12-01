# 高密度集積とアイドル管理 (10 min)

このセクションのゴールは、2 台のワーカー上で 20 個のエージェントを実行し、複数の Actor が同時にワーカーを必要としたときに何が起きるかを観察し、Substrate がアプリケーションに委ねている唯一の要素である**「Actor がいつアイドル状態になったかを判断する」**仕組みを追加することです。

## 手順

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

## 何が起きたのか
- **高密度集積**はアイドル状態の Actor をサスペンドすることから生まれます。同時に起きている Actor が最大 2 つであるため、20 個の Actor が 2 台のワーカーに収まります。各ワーカーには Actor 間で共有する `cpu: 1` の制限があり、各 Actor は `cpu: 1`（`cpuMillicores: 1000`）を要求します。Substrate のワーカーは複数の Actor を同時にホストできるため、ワーカーの CPU 制限を増やす（または各 Actor の CPU 要求を減らす）ことで、より多くのアクティブな Actor を各ワーカーに詰め込むことができます。
- **リクエストパーキング**はトラフィックバーストを吸収します。受信リクエストは、ターゲットの Actor がワーカーを取得するまで、ルーターのタイムアウト予算の上限まで待機します。
- **アイドル検知はアプリケーションの責務です。** 何が「アイドル」を意味するかを知っているのはあなたのアプリケーションだけだからです。すべてのトラフィックを観測するゲートウェイやフロントドアは、それを実装する自然な場所です。本番システムでは `WorkerPool` 自体もオートスケールします（オプションラボ G を参照）。
- **早めにサスペンドする。** このクラスタ構成では、スナップショットは約 1 MB（P95 は約 4 MB）です。サスペンドには約 0.4 秒、復元には約 0.25 秒かかります。スナップショットあたりの 5 回の Cloud Storage 書き込みコストは約 $0.000025 であるのに対し、`c3-standard-4` ワーカーのコストは 1 秒あたり約 $0.00006 です。数秒以上アイドル状態が続く Actor はサスペンドした方が安価であり、このワークショップで `IDLE_AFTER` を `3s` に設定しているのはそのためです。主なトレードオフは、次のリクエストが復元を待つ頻度をどの程度許容するかです。
- **アイドルとは「追跡対象の処理が実行されていないこと」を意味します。** Actor をサスペンドすると、ゲートウェイをバイパスしたバックグラウンド処理（ステップ 7）も含め、サンドボックス内のすべてが凍結されます。

## チェックポイント
```bash
make verify MODULE=5
```
**行き詰まったら:** `make catch-up MODULE=6` を実行してください。

次へ: [フリートのオブザーバビリティ](../06-observe/README.md)
