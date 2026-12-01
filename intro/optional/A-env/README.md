# オプションラボ A — `agent-substrate/env` を使ったエージェント環境 (30〜45 分)

> **クラスタへの影響:** Namespace スコープ。ワークショップの隣に `ate-env` namespace、Atespace、WorkerPool を追加します。`workshop` 内のリソースは一切変更されません。

[`agent-substrate/env`](https://github.com/agent-substrate/env) は、Substrate Actor 内で動作する**サンドボックス化されたシェル環境**を LLM（またはあなた自身）に提供します。環境を作成し、コマンドを実行し、ファイルの読み書きを行い、スリープさせることができます。復帰時にはファイルがそのまま保持されています（自分のクラスタで確認してください — ステップ 2 の注記を参照）。CLI、Go クライアント、Python クライアント、および組み込みの **MCP** サーバーを公開しています。

これはモジュール 4〜5 で構築したパターン（サスペンド可能な Actor の前段に常時稼働 API を配置する構成）を製品化したものです。

> **env はアルファ版かつ v1 未満です。** `env` のタグ付きリリース（最新: `v0.0.10`）には、私たちの Substrate ビルドに近いバージョンを固定しているものがありません。そのため、このラボでは `main` ブランチの特定コミットに `env` を固定しています。選択前に実施した互換性チェックについては、以下の「どの env コミットを使うか、およびその理由」を参照してください。

## どの env コミットを使うか、およびその理由

このワークショップの `SUBSTRATE_REF` は `v1.0.0` です（`app/go.mod` に `go.ate.dev/substrate v1.0.0` として固定）。

`env` のすべてのタグと `main` を確認した結果は次のとおりです:

| env ref | substrate 固定バージョン (`go.mod`) | `v1.0.0` との互換性 |
|---|---|---|
| `v0.0.7`–`v0.0.10` | `v0.0.0-20260717234919-a2d55e99e02e` (2026-07-17) | `v0.2.0` より前（`readyz`、`snapshotsConfig`） |
| `2c780cd` | `go.ate.dev/substrate v0.5.1-0.20261018212731-ddb46651d605` (2026-10-18) | [`patch-env-v060.py`](./patch-env-v060.py) を適用することで `v1.0.0` に一致（`ServiceAccount/ate-env-api`、`ate-env manifest access-policy`、`sandboxConfig` なしの `workerSelector`、`ate.dev/v1` `WorkerPool`、`go.ate.dev/substrate/api/ateapi/v1`、クラスタデフォルトのスナップショット保存先、および整数の `cpuMillicores`/`memoryBytes` 制限） |

このラボでは `env` を次のコミットに固定します:

```
ENV_REF=2c780cd94891c134cd10375a30a5e1e662ee2c2d   # env, 2026-10-18
```

小さなべき等パッチスクリプト（[`patch-env-v060.py`](./patch-env-v060.py)）により、`ateapi`/`v1` のインポート、`ResourceRequirements`、`SnapshotConfig` が更新され、`go.ate.dev/substrate` が `v1.0.0` に引き上げられます。

## 始める前に知っておくべき 2 つのこと

- **ゲストイメージにはほとんど何も含まれていません。** `ate-env-guest` のコンテナベースは公式の `bash` イメージ（Alpine + `bash`、env の `.ko.yaml` で指定）です。ベースイメージを自分で変更しない限り、`curl`、`python3`、`pip` は含まれていません。以下のステップ 3 で実際に含まれているものを確認し、egress チェックには `curl` の代わりに `wget`（Alpine の busybox の一部）を使用します。後から Python 対応のベースイメージを追加する場合に備えて、`pip`/PyPI へのアクセスを制限しておくことには依然として価値があります（ステップ 5 でポリシーを設定する理由はここにあります）。
- **`/work` ディレクトリは存在しません。** ゲストのファイルシステムとプロセスルートのデフォルトは `/` です（env 自身のクイックスタートでも `/note.txt` のようなパスに書き込みます）。そのため、このラボでも同様にします。自分で作成しない限り、スクラッチディレクトリが存在すると仮定しないでください。

## 1. ビルドとインストール（すべてのイメージを自分でビルド）

```bash
source scripts/env.sh   # workshop.env into this shell (bash or zsh): KO_DOCKER_REPO, BUCKET_NAME, REPO_ROOT, …
ENV_REF=2c780cd94891c134cd10375a30a5e1e662ee2c2d
git clone https://github.com/agent-substrate/env .workshop/env 2>/dev/null; git -C .workshop/env fetch origin "$ENV_REF" && git -C .workshop/env checkout "$ENV_REF"
cd .workshop/env
python3 "$REPO_ROOT/optional/A-env/patch-env-v060.py" .
go build ./... && go test ./cmd/ate-env/
export KO_DOCKER_REPO
API_IMAGE=$(ko build --base-import-paths ./cmd/ate-env-api)
GUEST_IMAGE=$(ko build --base-import-paths ./cmd/ate-env-guest)
go build -o "$REPO_ROOT/bin/ate-env" ./cmd/ate-env
cd "$REPO_ROOT"

# --replicas 2 matches this workshop's WorkerPool size (module 2); env's own default is 5.
# Pre-create the ate-env atespace and grant ate-env-api's ServiceAccount editor on it (v0.6.0+ enforces
# OpenFGA authorization by default):
kubectl ate create atespace ate-env 2>/dev/null || true
ate-env manifest access-policy | kubectl ate create access-policy -a ate-env -f - 2>/dev/null || true
ate-env manifest --api-image "$API_IMAGE" --worker-image "$(cat .workshop/worker-image)" --replicas 2 \
  | kubectl apply -f -
kubectl -n ate-env rollout status deploy/ate-env-api
ate-env manifest template --guest-image "$GUEST_IMAGE" --snapshots-bucket "gs://$BUCKET_NAME/ate-env/" --cpu 1 --memory 512Mi \
  | kubectl ate create actor-template -f -
kubectl ate get atespaces                                      # "ate-env" is listed next to "workshop"
kubectl ate get actor-template default-template -a ate-env     # repeat until GOLDEN TAG is set (~20s)
```

これにより、Kubernetes namespace `ate-env`（`ate.dev/api-access: "true"` ラベル付き）が作成され、専用の WorkerPool（`default-template-workerpool`、2 ワーカー。Pod の CPU やメモリ制限を設定しないため、モジュール 5 の 1-CPU ワーカーとは異なり `kubectl ate get workers -n ate-env` では各ワーカーがノード全体を提供しているように表示されます）と、ゲートウェイの役割を果たす `ate-env-api` Deployment（サスペンド可能な環境 Actor へプロキシする唯一の常時稼働コンポーネント）がデプロイされます。`ate-env` 自体はプレーンな Go バイナリであり、イメージのビルドもクラスタアクセスも不要で、API サービスへのアドレスだけで動作します。

## 2. 環境を使用する

```bash
scripts/forward.sh ate-env-api ate-env svc/ate-env-api 7777 7777   # background port-forward; `make stop-forwards` stops it
ate-env create dev1
ate-env dev1 shell 'uname -a; echo hello > /note.txt; ls -la /note.txt'
echo "print('hi from the sandbox')" | ate-env dev1 write /hi.py
ate-env dev1 read /hi.py
ate-env suspend dev1
kubectl ate get actors -a ate-env            # dev1 SUSPENDED
ate-env dev1 shell 'cat /note.txt'       # auto-resumes; verify the file is still there
```

> **自分のクラスタで確認:** env の `ActorTemplate`（上記の `manifest template` で作成）は `snapshotConfig.preferredFidelity: SNAPSHOT_FIDELITY_MEMORY` を設定しているため、明示的な `durableDir` ボリュームがなくても `/note.txt`（rootfs オーバーレイ内）とメモリ上の状態がサスペンドをまたいで保持されます（モジュール 3 の `SNAPSHOT_FIDELITY_MEMORY` と `SNAPSHOT_FIDELITY_VOLUMES` の比較を参照）。

## 3. 多重化（マルチプレキシング）

```bash
for i in $(seq 1 10); do ate-env create env$i; ate-env env$i shell "echo env$i > /id"; ate-env suspend env$i; done
kubectl ate get actors -a ate-env
ate-env env7 shell 'cat /id'
```

10 個の環境を 2 つのワーカーで実行しています — モジュール 5 のスウォームと同じ高密度集積の仕組みです。

そのうちのいくつかがまだレジュームしている間に、ゲストイメージ内に実際に何があるか確認しましょう:

```bash
ate-env dev1 shell 'which curl python3 pip wget sh; cat /etc/os-release | head -2'
```

「始める前に知っておくべき 2 つのこと」で説明したとおり、`curl`、`python3`、`pip` は空で返り、`wget` と `sh` が見つかるはずです。

## 4. MCP 経由で操作する

API は `POST /v1alpha/envs/{id}/mcp` で組み込み MCP サーバーを公開しており、`read_file`、`write_file`、`shell` のツールを提供します（`ENV_REF` 時点の `internal/mcp/tools.go`。env のトップレベル README には `edit_file`、`glob`、`grep` も記載されていますが、このコミットでは登録されていません）。トランスポートには MCP の **Streamable HTTP** を使用するため、単純な JSON 応答であっても、生成可能な両方のレスポンス形式を指定する `Accept` ヘッダーが必要です:

```bash
curl -s -X POST localhost:7777/v1alpha/envs/dev1/mcp \
  -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}' | jq '.result.tools[].name'
curl -s -X POST localhost:7777/v1alpha/envs/dev1/mcp \
  -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"shell","arguments":{"command":"cat /note.txt"}}}' | jq
```

任意の MCP クライアントをその URL（`http://localhost:7777/v1alpha/envs/dev1/mcp`）に向けるだけで、LLM は永続的でサンドボックス化された、サスペンド可能なシェルとファイルツールを利用できるようになります。

## 5. egress をロックダウンする（env はポリシーを設定しない）

ワークショップで学んだとおり、EgressPolicy を持たない Actor にはアウトバウンドネットワークが一切許可されません。実際のコーディングエージェント用サンドボックスをロックダウンするように、PyPI だけへのアクセスを許可してみましょう:

```bash
source scripts/ate-api.sh
egressctl -a ate-env apply -f optional/A-env/egress-pypi.yaml --all
ate-env suspend dev1
ate-env dev1 shell '
  wget -q --no-check-certificate -T 5 -O /dev/null https://pypi.org/simple/ && echo "pypi: reachable" || echo "pypi: FAILED (check the policy)"
  wget -q --no-check-certificate -T 5 -O /dev/null https://example.com 2>/dev/null && echo "example.com: reachable (should not happen)" || echo "example.com: denied"
'
```

ここでは「始める前に知っておくべき 2 つのこと」で述べた理由により、`curl` の代わりに `wget` を使用しています。なぜ `--no-check-certificate` が必要なのでしょうか? `https` ホスト名ルールでは、egress ゲートウェイが TLS を終端し、`pypi.org` 用に発行した証明書（ゲートウェイの MITM CA `egress-mitm.ate.dev` にチェーンする証明書）を提示するためです。env テンプレートはその CA をマウントしていないため（[ラボ J](../J-credential-injection/README.md) のステップ 5 で `systemInfo` trust-bundle ボリュームを使ったマウント方法を紹介しています）、検証を行うクライアントは `certificate verify failed` で停止します。いずれにせよ、ここで重要なのは 2 行の対比です。`pypi.org` はゲートウェイを通過し、`example.com` は拒否されます。

## 6. ダッシュボードで確認する

モジュール 6 と同じシグナルを、`workshop` ではなく `ate-env` Atespace でフィルタリングして確認します:

```bash
make prometheus-ui   # http://localhost:9090
```

Prometheus UI（または Cloud Console → Monitoring → Metrics Explorer → PromQL）に貼り付けてください:

| 確認項目 | PromQL |
|---|---|
| フリート: env のプール上のワーカー状態 | `max by ("ate.worker.state") ({"ate.workerpool.workers", "ate.workerpool.name"="default-template-workerpool", cluster="ate-cluster"})` |
| 多重化: 約 10 個の環境で 2 つ以上のワーカーが必要になったか? | `{"ate.workerpool.desired_workers", "ate.workerpool.name"="default-template-workerpool", cluster="ate-cluster"}` vs `{"ate.workerpool.ready_workers", "ate.workerpool.name"="default-template-workerpool", cluster="ate-cluster"}` |
| envN のサスペンド/レジューム遅延 | `histogram_quantile(0.95, sum by (le, "ate.actor.operation.name") (rate({"ate.actor.lifecycle.operation.duration_bucket", cluster="ate-cluster"}[5m])))` |
| `ate-env envN shell` はレジュームをトリガーしたか、それともウォーム状態の Actor に接続したか? | `sum by ("ate.router.resume") (rate({"atenet.router.route.duration_count", top_level_controller_name="atenet-router", cluster="ate-cluster"}[5m]))` |

Cloud Console → Logging → Logs Explorer でも、モジュール 6 と同じ Actor ごとのビューが使えます。Atespace を入れ替えるだけです（ateapi は `labels` ではなく `jsonPayload` に書き込みます）:
```
resource.type="k8s_container"
resource.labels.cluster_name="ate-cluster"
resource.labels.namespace_name="ate-system"
"Actor state changed"
jsonPayload."ate.atespace"="ate-env"
```
すでに構築したフリートの隣で、`dev1`/`env1`…`env10` フリート全体がサスペンドとレジュームを繰り返す様子が確認できます。ワークショップ独自の Cloud Monitoring ダッシュボード（`observability/dashboard.json`、モジュール 0 で適用）と Substrate の 3 つのダッシュボード（`make dashboards` で適用）は `workshop` Atespace と `agents` WorkerPool に固定されているため、`ate-env` のトラフィックを直接表示することはできません。この Atespace については、モジュール 6 で Prometheus UI を使ったのと同じように上記のアドホッククエリを使用してください（`workshop.env` の `CLUSTER_NAME` が `ate-cluster` でない場合は、上記クエリの `ate-cluster` を置き換えてください）。

## コードを読む

- `cmd/ate-env/manifest.go`: env が namespace、WorkerPool、`ServiceAccount/ate-env-api`、API Deployment/Service をどのように生成するか、また個別の `manifest access-policy` と `manifest template` サブコマンドについて確認できます。モジュール 2 で自分で作成したマニフェストと比較してください — `buildWorkerPool` は WorkerPool に `ate-env/workerpool: default-template-workerpool` というラベルを付け、`buildActorTemplate` は一致する `workerSelector` を設定して、env の Actor がワークショップの `agents` プールではなく `default-template-workerpool` 上で実行されるようにしています。
- `internal/ate/client.go`: 2 つ目の本番向け ateapi クライアント実装です — TLS、呼び出しごとに再読み込みするベアラー トークンファイル、およびあなたのゲートウェイと同じ `ate-target-actor` ルーターヘッダーを使用しています。その `fileTokenCreds` を `app/internal/ateclient` の `fileToken` と比較してみてください。同じアイデアを独立して実装したものです。

## クリーンアップ

```bash
for e in dev1 $(seq -f 'env%g' 1 10); do ate-env delete "$e"; done
kubectl ate delete actor-template default-template -a ate-env
kubectl ate delete atespace ate-env
ate-env manifest --api-image x --worker-image x | kubectl delete -f - --ignore-not-found
make stop-forwards   # stops step 2's ate-env-api forward (and the workshop's other port-forwards)
```

## 次へ

続けて[オプションラボ B — `google/ax` による宣言的タスクとワークスペース](../B-ax/README.md)（`ax ssh` を動かすために `ax-task-runner` 内に `env` のゲスト gRPC サーバーを組み込んでいます）に進むか、他のオプションラボについて[モジュール 7 — まとめ](../../modules/07-wrap-up/README.md)に戻ってください。
