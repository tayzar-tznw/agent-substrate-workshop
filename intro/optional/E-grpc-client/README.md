# オプションラボ E — 独自の gRPC クライアント (アウトライン)

> **クラスタへの影響:** Namespace スコープ。自分自身の Actor の一覧取得、作成、サスペンド、レジュームを行うクライアントプログラムを作成します。

**目標:** `kubectl ate` やゲートウェイを経由せず、ateapi を直接操作して Actor の一覧取得、作成、サスペンド、レジュームを行う Go プログラムを作成します。

**必要なもの:** ワークショップの `app/internal/ateclient` パッケージ（`Dial`、`TLSConfig`、ファイルトークン認証情報 — このチェックアウトに含まれていることを確認済み）と、`scripts/ate-api.sh`（すでに `scripts/lib.sh` の `port_forward` をラップしているため、読み込むだけで `kubectl port-forward` を手動実行せずに済みます。bash でも zsh でも動作し、シェルのオプションを変更しません）。

1. `source scripts/ate-api.sh` を実行して `ATE_API_ADDR`、`ATE_TOKEN_FILE`、`ATE_CA_FILE` を取得します。これらは `kubectl-ate` 自身が使用しているものと同じアドレス/トークン/CA です（ポートフォワード経由の `api.ate-system.svc:443`、`api.ate-system.svc` 向けの短命トークン、および `servicedns.podcert.ate.dev/identity` ClusterTrustBundle）。
2. `app/cmd/egressctl/main.go` を `app/cmd/fleetctl/main.go` にコピーし、フラグ解析と `ateclient.Dial` の呼び出しをそのまま残します。`Dial` は `ateapipb.ControlClient` を返し、必要な RPC（`ListActors`、`ResumeActor`、`SuspendActor` など）がすべて揃っています。
3. `list`（ページング付きの `ListActors` — ページングループの形については Substrate の `cmd/kubectl-ate/internal/cmd/actor.go` にある `getActorsCmd` を参照）、`wake NAME`（`ResumeActor`）、および `sleep-all`（`state` が `ACTOR_STATE_RUNNING` のすべての Actor に対する `SuspendActor`）を実装します。
   `ResumeActorResponse` 自体には独自のステータスはなく、Actor（`GetActor().GetStatus()`）と `GetResumed()` ブール値をラップしています。また、ゲートウェイのアイドルサスペンダー（`IDLE_AFTER=3s`、モジュール 5）は、`fleetctl wake` がレジュームしたものを含め Atespace 内の*すべての* `RUNNING` 状態の Actor に対して作用するため、`wake` の数秒後に `list` を実行すると再び `SUSPENDED` と表示されます。`wake` の直後に `sleep-all` を実行するか、先に `make idle-off` を実行してください（終了後は `make idle-on` で戻します）。
4. `internal/idle` のテストと同様に、`app/internal/testutil.FakeControl` を使ってフェイクサーバーテストを追加します（`StartFake` は TLS 上でインプロセスのフェイク ateapi を起動します）。注意: このチェックアウト時点では、`FakeControl` は `ListActors` と `SuspendActor`（および EgressPolicy 関連の動詞）を実装していますが、`ResumeActor` は未実装です。そのため、フェイクに対して `wake` のテストを実行する前に小さな `ResumeActor` スタブを追加する必要があります。扱いやすい構成としては、`main` に `run(args []string, out io.Writer) error` を持たせ、テストから `StartFake` のサーバーを指す `-addr`/`-ca-file` を渡して `run` を呼び出すようにすると、実際の CLI と同じ `ateclient.Dial` パスを通ってテストできます。
5. 発展課題: `watch`（一定間隔で `ListActors` をポーリングし、状態遷移を出力する — ポーリング間で Actor リストの差分を取ります）。

ステータス: アウトライン — コントリビューションを歓迎します。
