# Hello Actor (15 min)

このセクションのゴールは、エージェントのイメージをビルドし、それを実行するためのワーカーを Substrate に与え、テンプレートを登録し、Actor を作成して、ルーター経由でリクエストを送信することです。

![Hello Actor シーケンス図](../img/02-hello-actor.svg)

## 手順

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
   ゴールデンスナップショットが作成されると `until` ループが終了し、次のコマンドの `GOLDEN TAG` 列に表示されます。約 5 分経っても終了しない場合は、`Ctrl+C` を押して[トラブルシューティングガイド](../../instructor/troubleshooting.md)を確認してください。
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

## 何が起きたのか
- **`WorkerPool`** はキャパシティ（事前に起動された汎用ワーカー Pod）を提供します。**`ActorTemplate`** は何を実行するかを定義します。**`Actor`** は独自の ID と状態を持つ個別のインスタンスです。Actor は Pod と 1:1 に対応しているわけではなく、選択されたプール内のどのワーカーでもそのテンプレートのどの Actor でも実行できます。
- `workload: workshop-agent` ラベルは 2 つの異なる目的を果たします。`WorkerPool` 上ではテンプレートの `workerSelector` がプールを選択するためにこれに一致させ、Pod テンプレート（`spec.template.labels`）上では Kubernetes がこれをワーカー Pod に付与することで `kubectl get pods -l workload=workshop-agent` で見つけられるようにします。
- `create actor` は軽量な操作です。ゴールデンスナップショットを指すデータベースレコードを書き込むだけです。Actor が最初に実行されるのは、リクエストが到着したときです。
- `kubectl ate` は **`ateapi`** を呼び出す `kubectl` プラグインです。Actor は etcd ではなく Postgres に格納されているため、`kubectl get actors` は存在しません。

## チェックポイント
```bash
make verify MODULE=2
```
**行き詰まったら:** `make catch-up MODULE=3` を実行してください。`agent-v1` またはその Actor が壊れた状態で存在する場合は、`make catch-up MODULE=3 RESET=1` を実行して削除し、ソリューションから再作成してください。

次へ: [サスペンドとレジューム](../03-suspend-resume/README.md)
