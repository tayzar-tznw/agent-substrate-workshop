# エージェント化する (13 min)

このセクションのゴールは、Actor に認証情報を渡すことなくモデルバックエンドを提供することです。常時稼働の**ゲートウェイ**がモデルへのアクセス権を保持し、デフォルト拒否の**エグレスポリシー（egress policy）**によって Actor がゲートウェイ以外には一切到達できないようにします。

![エージェントゲートウェイとエグレスのフロー](../img/04-make-it-an-agent.svg)

## なぜゲートウェイを使うのか？
- **テンプレートの環境変数はリテラル値であり、すべてのスナップショットに焼き込まれます。** テンプレートに API キーを入れると、Substrate はそれを Cloud Storage に書き込み、すべてのクローンに含めてしまいます。
- Actor には Kubernetes ServiceAccount トークンが付与されません。ゲートウェイには付与されるため、ゲートウェイが **Workload Identity** を使用して Gemini を呼び出します。
- ゲートウェイは常時稼働で軽量です。一方、Actor はリソースを多く消費し、サスペンド可能な部分です。**プレゼンス（presence）**（常時稼働）と**コグニション（cognition）**（サスペンド可能）のこの分離こそが、Substrate 上の本番エージェントシステムを支える中核パターンです。

## 手順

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

## モデルが利用できない場合
`MOCK_LLM=true make gateway` を実行するか、稼働中の Deployment を `kubectl -n workshop set env deploy/gateway MOCK_LLM=true` で更新してください。ワークショップのそれ以外の部分はすべて同じように動作します。一度ゲートウェイが起動すると、`make gateway` および `make catch-up` は稼働中の `MOCK_LLM` の値を保持します（`workshop.env` が設定するのは初期デプロイ時のみです）。元に戻すには `MOCK_LLM=false make gateway` を実行してください。

## 何が起きたのか
- Actor は**シークレットを一切保持しません**。Workload Identity がゲートウェイの Kubernetes ServiceAccount を `roles/aiplatform.user` にバインドしています。
- **エグレスは Actor ごと、かつデフォルト拒否です。** ポリシーのない Actor はアウトバウンド接続を一切開けません。ゲートウェイに限定したホスト名ルールが、この構成における最小権限アクセスを提供します。なお、ホスト名ルールは `/v1/model` だけでなくホスト全体（`gateway.workshop.svc.cluster.local`）へのアクセスを許可する点に注意してください。同じ Service が `/chat/{actor}`、`/actors/…`、`/metrics` も提供しているため、モデルエンドポイントに到達できる Actor はそれらのパスにも到達できてしまいます。本番デプロイでは `/v1/model` を専用の Service で提供し、そのホスト名のみを許可します。
- エグレスプロキシは数秒ごとに `ateapi` からポリシーを更新し、すべてのリクエストの `Host` ヘッダーを Actor の現在の `EgressPolicy` と照合します。ポリシーの更新は、サスペンド・レジューム・再起動を必要とせず、*実行中*の Actor の次のアウトバウンド呼び出しに即座に適用されます。
- ゲートウェイの `/chat/{actor}` エンドポイントは軽量な**フロントドア**として機能し、`ate-target-actor` ヘッダーを設定して、必要に応じてルーターが Actor をレジュームします。「高密度集積とアイドル管理」セクションでは、ゲートウェイがアイドル状態の Actor を*いつ*サスペンドすべきかも判断するようになります。

## チェックポイント
```bash
make verify MODULE=4
```
**行き詰まったら:** `make catch-up MODULE=5` を実行してください。`agent-v3` またはその Actor が壊れた状態で存在する場合は、`make catch-up MODULE=5 RESET=1` を実行して削除し、ソリューションから再作成してください。

次へ: [高密度集積とアイドル管理](../05-density-idle/README.md)
