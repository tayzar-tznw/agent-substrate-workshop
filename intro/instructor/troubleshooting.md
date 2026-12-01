# トラブルシューティング

各項目には**症状（Symptom）**、**原因（Cause）**、**対処法（Fix）**が記載されています。大きく遅れている参加者は `make catch-up MODULE=N` を実行することで、モジュール `N-1` の検証済み終了状態を再現できます。これは不足しているものだけを作成します。参加者が作成したテンプレートや Actor が壊れている場合は `RESET=1` を追加してください。catch-up がステージングする最新のテンプレート（N=3 の場合は `agent-v1`、N=4 の場合は `agent-v2`、N≥5 の場合は `agent-v3`）とそこから作成されたすべての Actor を状態にかかわらず削除し、ソリューションから再ビルド・再作成します。

## インストール

| 症状 | 原因 | 対処法 |
|---|---|---|
| インストールが Pod 待機でハングする; ateapi Pod が ClusterTrustBundle マウントエラーで `ContainerCreating` のまま停止する | クラスタが `certificates.k8s.io/v1`（または `v1beta1`）の `ClusterTrustBundle` および `PodCertificateRequest` を提供していない（GKE 1.37+ はデフォルトで `v1` を提供） | クラスタが GKE 1.37+ を実行していることを確認するか、`gcloud container clusters update $CLUSTER_NAME --enable-kubernetes-unstable-apis=certificates.k8s.io/v1beta1/clustertrustbundles,certificates.k8s.io/v1beta1/podcertificaterequests`（10 分以上かかります）および `kubectl -n podcertificate-controller-system rollout restart deploy/podcertificate-controller` で API を有効化してください。`make preflight` は待機する前にこれをチェックします。 |
| ワーカー Pod が `Ready` にならない、または Actor の作成/レジュームが不可解な API/スキーマエラーで失敗する | WorkerPool の `workerImage` がコントロールプレーン（`ate-setup`、`kubectl-ate`）と**同じビルド**の `ateworker-gvisor` ではない。1 回の `install-substrate.sh` 実行で両方をピン留めする `make install` 経由では起きませんが、誰かが WorkerPool を手動編集したり、再インストールせずに `SUBSTRATE_REF` を変更したりすると発生します。 | 常に `scripts/render.sh` で WorkerPool をレンダリングしてください（手入力のタグではなく `.workshop/worker-image` を読み取ります）。`SUBSTRATE_REF` を変更した後は、WorkerPool を再適用する前に `make install` を再実行してください。それによって一致する新しい `.workshop/worker-image` が書き込まれます。 |
| `error: unknown command "ate" for "kubectl"` | `bin/kubectl-ate` は存在するが、参加者のシェル PATH に `bin/` が含まれていない。`make` ターゲットは内部でこれを追加するため動作し続け、問題が見えにくくなります。 | `agent-substrate-workshop/intro` から `export PATH="$PWD/bin:$PATH"`（モジュール 0 ステップ 7）を実行し、シェルの rc ファイルまたは `.envrc` に追加します。`make verify MODULE=0` と `make install-status` は正確な行を出力します。 |
| `ko build` がプッシュ時に 403 で失敗する | Artifact Registry 用の Docker 認証ヘルパーが構成されていない | `gcloud auth configure-docker ${REGION}-docker.pkg.dev`（これは `make gcp` のステップ 3 でもあるため、`make gcp` を再実行しても修正されます）。 |
| `v1.0.0-rc.2` 未満からのアップグレード後、`ate-setup deploy ate-system` が `ds/atelet` の待機でハングする、`ate.dev/v1` CRD の適用に失敗する、または `ateapi` がバンドル版 Postgres から `Worker` / `ActorTemplate` 行をアンマーシャルできない | クラスタで以前に Substrate `v1.0.0-rc.2` 未満が実行されており、`ate.dev/v1alpha1` CRD、`pvc/data-postgres-0` 内の `v1.0.0-rc.2` 未満の行/マイグレーション/スナップショット、`v1.0.0-rc.2` 未満のノードイメージキャッシュ（レイアウトバージョン 3 未満）、または `v0.5.0` 未満の `atelet-v0-*` DaemonSet が残っている（`install-substrate.sh` は CRD の移行、バンドル版 Postgres のリセット、ノードイメージキャッシュのクリアを自動で行いますが、手動で `ate-setup` を実行すると依然としてこれに遭遇します） | `make install` を実行してください（`ate.dev/v1alpha1` CRD、古い `atelet` DaemonSet、`v1.0.0-rc.2` 未満の `/var/lib/ate/image-cache`、および `v1.0.0-rc.2` 未満の `sts/postgres` / `pvc/data-postgres-0` を自動的にクリーンアップします）。 |

## Actor

| 症状 | 原因 | 対処法 |
|---|---|---|
| テンプレートに `goldenTag` が設定されない | ゴールデン Actor 用の空きワーカーがない — 両方のワーカーが他の Actor を実行中 | 先に Actor をサスペンドします（例: `kubectl ate suspend actor hello -a workshop`）。新しいテンプレートを作成するすべてのモジュールで前のものをサスペンドしているのはまさにこの理由からであり、`catch-up.sh` も同様に行います。 |
| テンプレート作成が拒否される: image must be digest-pinned | イメージ参照にタグしかなく、`@sha256:…` が付いていない（CEL アドミッションルールにより強制されています） | `scripts/render.sh` を使用してください。これは `make build-agent`/`ko build` によって書き込まれる常にダイジェスト固定された参照である `.workshop/agent-image` を読み取ります。 |
| ルータ経由の `curl` が約 60 秒後に `503` を返す | すべてのワーカーがビジー状態であり、パーキングバジェット（`atenet-router --parked-request-budget=60s`、Substrate のデフォルト 5 秒から `make install` で引き上げ済み）内に空きができなかった | モジュール 5 ステップ 4 では想定された動作です（それがデモの内容です）。それ以外の場合は、Actor をサスペンドするか、ゲートウェイのアイドルサスペンダーを有効にします（`kubectl -n workshop set env deploy/gateway IDLE_AFTER=3s`）。 |
| `curl` が即座に `503` を返す、または 5 秒でタイムアウトする | ルータの `--parked-request-budget` パッチが適用されておらず、Substrate デフォルトの 5 秒のままになっている | `make verify MODULE=1` はパッチされたフラグを確認し、欠落している場合は失敗します。`make install` を再実行してください。 |
| Actor の状態が `CRASHED` になる | エージェントプロセスが終了した、またはリストア後の `wakeupProbe`（`/readyz`）に失敗した | `kubectl ate logs actor NAME -a workshop` で理由を確認します。Substrate は `CRASHED` な Actor を自動ではレジュームしません。まず `kubectl ate revert actor NAME -a workshop` を試してください。クラッシュした（または実行中/一時停止中の）Actor は、直近のスナップショットを保持したまま直接 `SUSPENDED` に戻すことができるため、再作成なしで次のレジューム時にそこから復元されます。それでも解決しない場合は、`kubectl ate delete actor NAME -a workshop` で削除して再作成してください。 |
| モジュール 3 で `disk=-1` と表示される | `main.go` に `DataDir` が設定されていない、または `agent-v2` を作成する前にイメージが再ビルドされていない | `main.go` を修正して `make build-agent` を実行し、新しいテンプレートバージョン（例: `agent-v2b` — テンプレートのゴールデンスナップショットはイミュータブルなため、`agent-v2` をインプレースで編集することはできません）を作成します。あるいは `make catch-up MODULE=4 RESET=1` を実行します。これは `agent-v2` とその Actor（あらゆる状態の `memo`）を削除し、ワークショップの既知の正常なソリューションからイメージを再ビルドして両方を再作成します。`RESET=1` を付けないと、catch-up は不足しているもののみを作成し、壊れた `agent-v2` はそのまま残します。 |

## ゲートウェイと下り通信（egress）

| 症状 | 原因 | 対処法 |
|---|---|---|
| チャットが `502 model call failed` を返す | デフォルト拒否の egress: Actor に `EgressPolicy` が一切設定されていない — ポリシーがないということは、拒否されるトンネル以前にトンネル自体が存在しないことを意味します | ポリシーを適用します: `make egress POLICY=modules/04-make-it-an-agent/manifests/egress-gateway.yaml ACTOR=buddy`。 |
| ポリシー適用直後の数秒間、チャットが引き続き `502` を返す | `atenet-egress` は各 Actor のポリシーを最大 `DefaultPolicyCacheTTL`（Substrate のルータでは 10 秒）キャッシュするため、`apply` 直後に届いたリクエストには古い「ポリシーなし」の応答が返ることがあります | 数秒後に（1 回）リトライしてください。**サスペンドやレジュームは不要です** — ポリシーは**実行中**の Actor の次のアウトバウンド呼び出しに自動で反映されます。モジュール 4 ステップ 4 でこれを明示的に説明しており、`scripts/catch-up.sh` も同じ理由で短いスリープ後に 1 回リトライしています。 |
| `make egress` が `Unauthenticated` または TLS エラーで失敗する | トークンの期限切れ、または `.workshop/` 配下にキャッシュされた古い CA バンドル | 再実行するだけで解決します — （`scripts/egress.sh` が source する）`scripts/ate-api.sh` は実行のたびに新しいトークンを発行し、ClusterTrustBundle を再取得します。 |
| `/v1/model`（またはチャット応答）が `"backend": "mock-fallback"` を返し、`make verify MODULE=4` が失敗する | Gemini 呼び出しが失敗し、ゲートウェイがそのリクエストにモックから応答した。これはリクエストごとに発生し、起動時に Gemini クライアントを作成できない場合にも発生します。ほとんどの場合、ゲートウェイの Workload Identity バインディング（`roles/aiplatform.user`）がまだ伝播中であるか欠落していることによる 403 です。404（廃止されたモデル、または誤ったロケーション）や 429（クォータ超過）も同じように見えます。 | `/v1/model` の `upstreamError` フィールドにプラットフォームのエラーが表示され、`kubectl -n workshop logs deploy/gateway` には `model gemini failed (…)` と記録されます。`make gcp` を再実行し（べき等なので IAM バインディングを再実行しても安全です）、1〜2 分待ってください。404 の場合は `workshop.env` の `GEMINI_MODEL` と `MODEL_LOCATION` を確認し（`workshop.env.example` を参照）、`make gateway` を実行します。その間、モデルなしで先に進めるには `kubectl -n workshop set env deploy/gateway MOCK_LLM=true` を実行します。その後の `make gateway`/`make catch-up` 実行時もその設定は維持され、`MOCK_LLM=false make gateway` で元に戻ります。 |
| ゲートウェイが `idle check: rpc error: code = PermissionDenied …` または `code = Unauthenticated …` をログ出力する（`app/internal/idle/idle.go` の `Suspender.Run` が正確に `idle check: %v` をログ出力します） | プロジェクションされたサービスアカウントトークンの audience が誤っている（トークン自体による `Unauthenticated`/`PermissionDenied`）、または代わりに TLS 関連のエラー（例: `x509:` 証明書メッセージ）が出ている場合は ClusterTrustBundle または PodCertificate のマウントが誤っているか、このクラスタでプロジェクションがサポートされていない | ゲートウェイ Deployment（`modules/04-make-it-an-agent/manifests/gateway.yaml.tmpl`）の `ate-token`/`ate-trust`/`ate-identity` ボリュームを確認します。特に **TLS/trust-bundle** エラーの場合、ゲートウェイで `ATE_API_INSECURE=true` を設定するとサーバー証明書の検証をスキップして回避できます。ただし、トークン audience による `Unauthenticated`/`PermissionDenied` エラーはそれでは**修正されません** — トークンはトランスポートセキュリティとは独立してチェックされるため、insecure モードにしても状況は変わりません。代わりにトークンの `audience`（`api.ate-system.svc` である必要があります）を修正してください。 |
| `kubectl -n workshop set env deploy/gateway IDLE_AFTER=…` の後にチャットがハングする、またはすべてのリクエストがタイムアウトする | `IDLE_AFTER` を設定するとゲートウェイ Deployment がロールアウトされ、古い Pod に向けられていた port-forward が終了するため | `make forward-gateway` を再度実行するだけです — （`scripts/lib.sh` 内の）`port_forward` は古いプロセスが終了していることを検知して新しいプロセスを起動するため、事前に自分で `pkill` する必要はありません。 |
| **Substrate が自動的に Actor をサスペンドしない** | 設計上の仕様です — 何をもって「アイドル」とするかを知っているのはアプリケーションだけです | これは修正すべきバグではなく、モジュール 5 の要点です。ゲートウェイのアイドルサスペンダー（`IDLE_AFTER`、`app/internal/idle`）がワークショップにおける解答であり、有効にするまではオフになっています。 |
| ルータ（`make forward-router`、`localhost:8080`）へ直接送った時間のかかるリクエストが 3〜5 秒後に `502` で失敗し、その後 Actor が SUSPENDED になる | ゲートウェイのアイドルサスペンダーはゲートウェイを通過するリクエストしか認識しません。そのため、ゲートウェイからは Actor がアイドルに見え、リクエストの途中でサスペンドしてしまいます。モジュール 5 ステップ 7 では意図的にこれを行っています。 | ゲートウェイ経由でリクエストを送信するか（`localhost:8081/actors/ACTOR/work`、`/chat/ACTOR`）、アイドルサスペンドをオフ（`IDLE_AFTER=0`）にしてください。凍結された処理は次に Actor が起動したときに再開されます。 |

## オブザーバビリティ

| 症状 | 原因 | 対処法 |
|---|---|---|
| クエリが何も返さない | メトリクスはそれを生成したトラフィックから 1〜3 分遅れて到着する | 少し待ち、常に新しいトラフィックが流れるよう 2 つ目のターミナルで `make load` を実行し続けてください。 |
| Substrate のプラットフォームメトリクスが空だが、ゲートウェイ自身のメトリクスにはデータが表示される | クラスタでマネージド OpenTelemetry 収集が有効になっていない | `make preflight` がこれを警告します。対処法: `gcloud beta container clusters update $CLUSTER_NAME --managed-otel-scope=COLLECTION_AND_INSTRUMENTATION_COMPONENTS`（`make preflight` が出力するものと同じコマンドです）。 |
| Prometheus UI に `403` / `permission denied` が表示される | `prometheus-ui` KSA に `roles/monitoring.viewer`（Workload Identity）が不足している | `make gcp` を再実行してロールを（再）バインドし、`kubectl -n workshop rollout restart deploy/prometheus-ui` を実行します。 |
| メトリクス名またはラベル名で PromQL パースエラーが発生する | Substrate の OTel 名はドット区切り（例: `ate.workerpool.workers`）であり、PromQL で引用符で囲む必要がある | 引用符で囲みます: `{"ate.workerpool.workers"}`、`sum by ("ate.worker.state") (...)`。定型クエリについては [observability/queries.md](../observability/queries.md) を参照してください。 |
| Prometheus UI にはデータが表示されているのに Cloud Console ダッシュボードが空になっている | ワークショップダッシュボードが作成されていない、または別のプロジェクトに対して作成された | `make dashboards` はべき等（`displayName` で一致判定）なので、再実行するだけです。 |
