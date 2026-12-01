# オプションラボ H — 50:20 構成の agent-swarm (30 min)

> **クラスタへの影響:** クラスタ全体に影響（クリーンアップ手順あり）。`external.metrics.k8s.io` APIService を占有し（先に [ラボ G](../G-hpa-workerpool/README.md) のクリーンアップを実行してください）、元に戻らない `atenet-router` フラグをパッチ適用し、フルスケール時には約 11.5 GiB のノードメモリを必要とします。ラボ I の前にクリーンアップを実行してください。

[agent-swarm](https://github.com/moficodes/agent-swarm) は、カンファレンス向けのリファレンスデモです。オートスケールされる WorkerPool（`conf-workers`、2〜5 Pod）上の 50 個の参加者 Actor（`attendee-01`…`attendee-50`）と、プレゼンター用の「ステージ」UI で構成されています。そのゲートウェイは下り（egress）の代わりに**リレー**を使用します。Actor 自体は外部通信（egress）を一切持たず、自ら外部を呼び出す代わりに `model_call` ステップを返し、ゲートウェイが Gemini を呼び出して結果をルータ経由で送り返します。モジュール 4 の「ゲートウェイのみが外部通信する（gateway-only-egress）」パターンと比較してみてください。

各 `conf-workers` Pod は同時に `DEMO_CONF_ACTORS_PER_WORKER` 個の Actor をホストします（デフォルトは 4）。`hack/deploy.sh` はワーカーの CPU 上限を「その数分の CPU + 500m」に設定し、各 Actor は 1 CPU を要求するため、この上限によってシート数が決まります（[モジュール 5](../../modules/05-density-idle/README.md) の共有バジェットルール）。デフォルトの最大 5 ワーカーでは、50 人の参加者のうち 20 人が同時に実行され、残りはサスペンド状態で待機します。HPA はワーカー需要（`partial` または `at_capacity` のワーカー数 + ルータで待機中の `DEMO_CONF_ACTORS_PER_WORKER` リクエストごとに 1 ワーカー）に基づいてプールをスケーリングします。

> **agent-swarm のチェックアウトに対してファクトチェック済み** — `README.md`、`hack/deploy.sh`、`manifests/workerpool.yaml.tmpl`、`manifests/actortemplate.yaml.tmpl`、`go.mod` に基づきます。
> - agent-swarm は、このワークショップの `SUBSTRATE_REF` と同じ `go.ate.dev/substrate v1.0.0` をピン留めしている必要があり、`manifests/workerpool.yaml.tmpl`（`apiVersion: ate.dev/v1`、`sandboxClasses`）、`manifests/actortemplate.yaml.tmpl`（`preferredFidelity: SNAPSHOT_FIDELITY_MEMORY`、`cpuMillicores`/`memoryBytes`、`sandboxConfig` や `storageLocation` なし）、および `conf-gateway` 用の OpenFGA `access-policy` を備えている必要があります。
> - ゲートウェイイメージは `ko` ではなく **`docker buildx`** でビルドされます（`hack/deploy.sh` の `conf_build_gateway` が `docker buildx build --platform=linux/amd64 --push` を実行します）。`ko` で解決されるのは**ワーカー**イメージ（`manifests/workerpool.yaml.tmpl` 内の `ko://go.ate.dev/substrate/cmd/ateworker-gvisor`）のみです。すべてを自身の `KO_DOCKER_REPO` にプッシュする点には変わりありません（`hack/deploy.sh` は Docker ビルドのターゲットレジストリとしてもこの環境変数を再利用します）が、`ko` に加えて `buildx` を備えた `docker` がインストールされている必要があります。
> - **`--patch-router` を維持してください。** agent-swarm の `hack/deploy.sh` は、`atenet-router` に対して少なくとも 60 秒の `--parked-request-budget`、60 秒以上の `--route-timeout`、および 120 秒以上の `terminationGracePeriodSeconds` を要求し、そうでない場合はデプロイを拒否します。このワークショップの `install-substrate.sh` はバジェット（60 秒）と猶予期間（120 秒）を設定しますが、その変更前にインストールされたクラスタには Substrate のデフォルトである 60 秒の猶予期間が残っているため、`hack/deploy.sh up` は「needs these changes」エラーで失敗します。`--patch-router` はこのケースをカバーします（3 つすべてを設定し、記載どおり削除時に元には戻されません）。

## 始める前に

agent-swarm は、`go.mod` にピン留めされた Substrate バージョンがクラスタ上で動作していない限りデプロイを拒否します。`main` ブランチは更新されるため、イベント前に `SUBSTRATE_REF` とのピン留めを再確認してください。
```bash
git clone https://github.com/moficodes/agent-swarm .workshop/agent-swarm
grep 'substrate ' .workshop/agent-swarm/go.mod     # expect v1.0.0, the SUBSTRATE_REF in workshop.env
```
バージョンが異なる場合、`hack/deploy.sh up` は停止してピン留めされたバージョンとクラスタのバージョンを表示します（agent-swarm の README には「Bumping Substrate」セクションがあります）。当日にどちらかのバージョンを更新するのではなく、ピン留めが一致する agent-swarm のコミットを使用してください。

agent-swarm の `hack/create-cluster.sh` と 1 回限りの `setup-gcp` プロジェクトセットアップはスキップします。ワークショップのクラスタと `make gcp` ですでに両方がカバーされています（GKE 1.37、アップグレード凍結、スナップショットバケット、レジストリ、Workload Identity バインディング）。

また、ワークショップの通常のツールに加えて、`buildx` プラグイン付きの `docker` も必要になります。

クラスタをワークショップと共有する際の注意点が 2 つあります。
- agent-swarm はクラスタの `v1beta1.external.metrics.k8s.io` APIService として prometheus-adapter をインストールするため、別のアダプタ（Stackdriver アダプタ、KEDA、または [ラボ G](../G-hpa-workerpool/README.md) の prometheus-adapter）がすでにそれを提供している場合は実行を拒否します。ラボ G を実施した場合は、先にそのクリーンアップを実行してください。
- ワーカーはワークショップの `agents` プールと同じ 2 台のノードに配置されます。デフォルトの 4 シートでは、各 `conf-workers` Pod が 500m CPU と 2304Mi メモリ（シートあたり 512Mi + 256Mi）を要求するため、5 台で合計約 11.5 GiB を消費します。Pod が `Pending` のままになる場合は、先に `make teardown` を実行するか、`DEMO_CONF_MAX_WORKERS` を下げてください。

## デプロイ

`source scripts/env.sh` は（ワークショップ全体で必須の）`PROJECT_ID` をエクスポートしますが、`hack/deploy.sh` は「`PROJECT_ID` が設定されているか」のみをモック対 Gemini の切り替えスイッチとして扱います（このワークショップの `MOCK_LLM` は**読み取りません**）。そのため、デフォルトでは新しい `conf-gateway` GSA を通じて実際の Gemini 呼び出しを行う形でデプロイされます。代わりにモック応答を使いたい場合は、`PROJECT_ID` を未設定にしたサブシェルで実行してください。

```bash
source scripts/env.sh   # workshop.env into this shell (bash or zsh)
cd .workshop/agent-swarm
export KO_DOCKER_REPO BUCKET_NAME VERTEX_LOCATION="$REGION" KO_DEFAULTPLATFORMS   # KO_DEFAULTPLATFORMS: linux/amd64 unless workshop.env says otherwise
# Optional, with defaults: DEMO_CONF_ACTORS=50 DEMO_CONF_MIN_WORKERS=2 DEMO_CONF_MAX_WORKERS=5 DEMO_CONF_ACTORS_PER_WORKER=4
( export PROJECT_ID; hack/deploy.sh up --patch-router )        # real Gemini calls, or:
( unset PROJECT_ID;  hack/deploy.sh up --patch-router )        # mock replies, no model cost
cd "$REPO_ROOT"
scripts/forward.sh conf-gateway ate-demo-conf svc/conf-gateway 8090 80   # never hand-roll `kubectl port-forward &`
open "http://localhost:8090/stage?key=$(kubectl get secret conf-gateway -n ate-demo-conf -o jsonpath='{.data.PRESENTER_TOKEN}' | base64 -d)"
```
`?key=` は Cookie を設定して `/stage` へリダイレクト（303）します（ブラウザ向けの動作です）。`curl` からアクセスする場合は、代わりにキーをヘッダーとして送信します: `curl -H "X-Presenter-Key: $KEY" localhost:8090/stage`。`hack/deploy.sh down` の後に再度 `up` を実行した場合は、Service の Pod が変わっているため、同じ `scripts/forward.sh` 行をもう一度実行してください。
2 つの `hack/deploy.sh up` 行は両方ではなく、どちらか一方を選択して実行してください。

## 確認すべきポイント
- `manifests/actortemplate.yaml.tmpl`: `preferredFidelity` は `SNAPSHOT_FIDELITY_MEMORY`（`v0.5.0` より前は `onCommit: SNAPSHOT_CONTENT_SCOPE_FULL`）であり、`durableDir` は一切ありません。会話履歴はチェックポイントされた Actor のメモリ内にのみ存在するため、サスペンド/レジューム（またはワーカー Pod の喪失）の際にはファイルではなくメモリスナップショットを通じて復元する必要があります。
- ステージヘッダー: Pod 数（「3 of 5」、または HPA がプールをリサイズしている間は「scaling N → M」）、シート数（Pod 数 × Pod あたりのシート数）、オーバーサブスクリプション比率（参加者数 ÷ シート数）が、ルータで待機中のターン数の横に表示されます。各ワーカーカードには、そのシートと各シート内の Actor が一覧表示されます。いくつかの参加者スロットから同時にチャットを送信し、`kubectl -n ate-demo-conf get hpa conf-workers -w` でプールが増える様子を観察してください。バーストから約 20 秒以内に拡張され、バースト終了から 5 分後に縮小します。
- ステージビューのライブワーカー状態および Actor 状態: これらをワークショップダッシュボードのクエリと照合し、対象をこの Atespace に切り替えて確認します。`observability/dashboard.json` と `observability/queries.md` は `workshop`/`agents` に固定されているため、[オプションラボ A](../A-env/README.md) が `ate-env` に対して行ったようにアドホックな PromQL を使用してください。

  | 確認事項 | PromQL |
  |---|---|
  | `conf-workers` のワーカー状態 | `max by ("ate.worker.state") ({"ate.workerpool.workers", "ate.workerpool.name"="conf-workers", cluster="ate-cluster"})` |
  | 2〜5 ワーカー上の 50 人の参加者: desired と ready の比較 | `{"ate.workerpool.desired_workers", "ate.workerpool.name"="conf-workers", cluster="ate-cluster"}` と `{"ate.workerpool.ready_workers", "ate.workerpool.name"="conf-workers", cluster="ate-cluster"}` |
  | `attendee-NN` のレジュームレイテンシ | `histogram_quantile(0.95, sum by (le, "ate.actor.operation.name") (rate({"ate.actor.lifecycle.operation.duration_bucket", "ate.template.name"="conf-agent", cluster="ate-cluster"}[5m])))` |

  `observability/queries.md` と同様、これらは `cluster="ate-cluster"` に固定されています（Managed Prometheus はクラスタ単位ではなくプロジェクト単位であるため）。自身の `CLUSTER_NAME` が異なる場合はマッチャーを変更してください。

  Logs Explorer では、ラボ A と同様に Atespace ラベルを切り替えます。
  `resource.type="k8s_container"`、`"Actor state changed"`、`jsonPayload."ate.atespace"="ate-demo-conf"`（ateapi は `labels` ではなく `jsonPayload` に Atespace を書き込みます）。
- `substrate-gaps.md`: メンテナによる「Substrate がまだ対応していないこと」のリストです。[モジュール 7](../../modules/07-wrap-up/README.md#limits-to-know-before-you-build) の制限事項リストと比較してみる価値があります。

## クリーンアップ
```bash
cd .workshop/agent-swarm
hack/deploy.sh down
cd "$REPO_ROOT" && make stop-forwards
```
`hack/deploy.sh down` を実行してもルータのフラグと `conf-gateway` サービスアカウントの IAM バインディングは残ります。これらも削除したい場合に実行する `gcloud` コマンドが画面に出力されます。

## 次へ
[モジュール 7 — まとめ](../../modules/07-wrap-up/README.md) に戻り、残りのオプションラボを確認してください。
