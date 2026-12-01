# サスペンドとレジューム (12 min)

このセクションのゴールは、サスペンド後に何が生き残るのか、スナップショットがどこへ保存されるのか、そしてルーターがどのようにして（場合によっては別のワーカー上に）Actor を復帰させるのかを確認することです。

![サスペンドとレジュームのフロー](../img/03-suspend-resume.svg)

## パート A: フルメモリ・サスペンド（テンプレート `agent-v1`）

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

## パート B: ディスクのみ・サスペンド（テンプレート `agent-v2`）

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

## テンプレートは不変（イミュータブル）
`agent-v1` を編集する代わりに、`agent-v2` を作成しました。テンプレートのゴールデンスナップショットには、コンテナイメージ、コマンド、環境変数、**およびスナップショット取得時点のプロセスのメモリ**が焼き込まれます。これらの設定のいずれかを変更する場合は、新しいテンプレートバージョンが必要です。既存の Actor は割り当てられたテンプレートを保持するため、`hello` は引き続き `agent-v1` を実行します。

## 何が起きたのか

| 機能 | `preferredFidelity: MEMORY` (`hello`) | `preferredFidelity: VOLUMES` (`memo`) |
|---|---|---|
| サスペンド時に保存されるもの | メモリと `durableDir` | `durableDir` のみ |
| レジューム時の動作 | プロセスを復元（同じ `bootID`） | プロセスをコールドブート（新しい `bootID`） |
| スナップショットサイズ | メモリフットプリント相当 | 書き込まれたファイル相当 |
| 適している用途 | ウォームなインメモリコンテキストを持つエージェント | ディスク上に状態を保存するエージェント |

- Actor をサスペンドするとワーカーが解放され、次の Actor がそのワーカーを使用できるようになります。これが少数のワーカーで多数の Actor を処理する仕組みであり、「高密度集積とアイドル管理」セクションで詳しく探ります。
- ルーターは Actor が起動するまでリクエストをパークすることで、`curl` に対してレジュームを透過的に見せます。
- スケジューラが、サスペンド前と**同じ**ワーカーにレジュームされた Actor を割り当てることがあります。ワーカーが 2 台しかない環境では想定内の動作であるため、ワーカー Pod が変わらなかった場合でも `make verify MODULE=3` は失敗ではなく警告をログ出力します。

## チェックポイント
```bash
make verify MODULE=3
```
**行き詰まったら:** `make catch-up MODULE=4` を実行してください。`agent-v2` またはその Actor が壊れた状態で存在する場合は、`make catch-up MODULE=4 RESET=1` を実行して削除し、ソリューションから再作成してください。

次へ: [エージェント化する](../04-make-it-an-agent/README.md)
