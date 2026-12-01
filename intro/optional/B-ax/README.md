# オプションラボ B — `google/ax` による宣言的タスクとワークスペース (30〜45 分)

> **クラスタへの影響:** Namespace スコープ。ワークショップの隣に `ax-system` namespace、`ax-workshop` Atespace、および `ax-workers` WorkerPool を追加します。`workshop` 内のリソースは一切変更されません。

[AX (`google/ax`, Agent eXecutor)](https://github.com/google/ax) は、Agent Substrate の上に構築された宣言的オーケストレーター（`ax.io/v1alpha1`）です。[ラボ A (`agent-substrate/env`)](../A-env/README.md) が命令型のサンドボックス化シェルを提供したのに対し、AX はあらゆるエージェントデプロイメントで繰り返し必要になる次の 3 つを `kubectl` スタイルのマニフェストとして提供します:

- **`Workspace`**: Git リポジトリ、シードファイル（`AGENTS.md` など）、MCP サーバー、スキルをあらかじめ組み込み、サンドボックスが最初から環境を整えた状態で起動できるようにします。
- **`Task`**: 1 つ以上の `Workspace`、コンテナイメージ、コマンド、環境変数をバインドし、Substrate の `ActorTemplate` および `Actor` へとリコンサイルします。
- **`Model`**: 各タスクの環境変数に分散させる代わりに、LLM プロバイダ設定と Kubernetes Secret 参照を 1 か所にまとめて管理します。

内部では、AX はこれらのマニフェストをモジュール 2〜5 で手作業により構築したのとまったく同じ Substrate プリミティブにコンパイルし、`ax ssh` を提供するために `agent-substrate/env` のゲスト gRPC サーバーをタスクランナー（`ax-task-runner`）に組み込んでいます。

```mermaid
flowchart LR
  CLI["ax CLI<br/>(apply, watch, ssh,<br/>suspend, resume)"] --> AXS["ax-server<br/>(ax-system)"]
  AXS --> R[(Redis<br/>Tasks, Workspaces,<br/>Models, Locks)]
  AXS -- "EnsureAtespace<br/>EnsureActorTemplate<br/>EnsureActor" --> API["ateapi<br/>(ate-system)"]
  CLI -- "ax ssh (gRPC +<br/>ate-target-actor)" --> RTR["atenet-router"]
  RTR --> W["ax-workers pod<br/>▶ ax-task-runner (PID 1)<br/>+ /workspace durableDir"]
```

## どの AX コミットを使うか、およびその理由

このワークショップの `SUBSTRATE_REF` は `v1.0.0` です（`app/go.mod` に `go.ate.dev/substrate v1.0.0` として固定）。

アップストリームの `google/ax` は古い Substrate コミット（`go.mod` 内で `v0.0.0-20260918201817-944abe3278b8`）を固定しています。このラボでは AX を次のコミットに固定します:

```
AX_REF=ac2332829f22360ff97b0ba34d94dd0dd782f17e   # google/ax main, 2026-10-12
```

ステップ 1 ではビルド前に [`optional/B-ax/patch-ax-v040.py`](patch-ax-v040.py) を実行して `v1.0.0` に対応させます:

1. **Substrate `v1.0.0` の proto およびモジュールパスの変更**: `github.com/agent-substrate/substrate/pkg/proto/ateapipb` → `go.ate.dev/substrate/api/ateapi/v1`（`v1.0.0`）、`ContainerReadyz` → `WakeupProbe` + `HttpGetAction`（ランナーの HTTP サーバーが起動した直後に Actor が `RUNNING` へ遷移するよう `/healthz` を指定し、その間 `TaskReconciler` が `/readyz?check=workspace` をポーリング）、`SnapshotsConfig`（`OnPause`/`OnResume` 付き）→ `SnapshotConfig`（`PreferredFidelity: SNAPSHOT_FIDELITY_VOLUMES`、クラスタの `--snapshot-location` を使うため `StorageLocation` を省略）、`ActorTemplate` から `SandboxConfig` を削除（サンドボックスクラスは `WorkerPool` が決定）、`ResourceRequirements.Limits`（`CpuMillicores: 1000`, `MemoryBytes: 536870912`）、`WorkerPodIp` → `WorkerPodIps`、`DeleteActorRequest.AnyState` の削除、`CreateAtespace` の前に `GetAtespace` を確認（事前作成された Atespace 上の `editor` が `global:root` に対する `can_create_atespace` を必要としないようにするため）、およびテンプレートのゴールデンスナップショット完了待ちの間 `EnsureActor` でリトライ（`FailedPrecondition`）。
2. **`ko` でビルドしたランナーパス**: AX の `.ko.yaml` はすでに `cmd/ax-task-runner` に `alpine/git:latest`（Alpine + `git`、`sh`、`wget`）を使うよう設定されており、`ko build` によって Docker なしで `@sha256:` ダイジェスト固定のランナーイメージを生成できます。パッチは `internal/substrate/client.go` の `DefaultGuestCommand` を `/usr/local/bin/ax-task-runner` から `ko` がバイナリを配置する `/ko-app/ax-task-runner` に切り替えます。
3. **`WorkerSelector`、`VOLUMES` フィデリティ用マーカーパス、および namespace スコープ RBAC**: AX タスクがワークショップの `agents` プールではなく専用の `ax-workers` プール上で実行されるよう `workerSelector: {workload: ax-worker}` を追加し、AX の初回実行マーカーディレクトリ（`internal/workspace/setup.go` の `DefaultAXDir`）を `/ax` から `/workspace/.ax` へ移動して `/workspace` の `durableDir` 内に配置し `SNAPSHOT_FIDELITY_VOLUMES` でのサスペンド/レジューム後も残るようにし（[モジュール 3 パート B](../../modules/03-suspend-resume/README.md#part-b-disk-only-suspend-template-agent-v2)）、`Namespace/ax-system` に `ate.dev/api-access: "true"` ラベルを付与し、デプロイメントが厳密に `ax-system` namespace スコープ内に収まるよう `deploy/ax-server.yaml` からクラスタワイドの Secret 用 `ClusterRole` と `ClusterRoleBinding` を削除します。

## 1. AX をビルドしてデプロイする（すべてのイメージを自分でビルド）

```bash
source scripts/env.sh   # workshop.env into this shell (bash or zsh): KO_DOCKER_REPO, BUCKET_NAME, REPO_ROOT, …
export PATH="$REPO_ROOT/bin:$PATH"
AX_REF=ac2332829f22360ff97b0ba34d94dd0dd782f17e
git clone https://github.com/google/ax .workshop/ax 2>/dev/null; git -C .workshop/ax checkout -f "$AX_REF"
python3 optional/B-ax/patch-ax-v040.py .workshop/ax
(cd .workshop/ax && go build ./... && go test ./internal/controller/ ./internal/workspace/)

export KO_DOCKER_REPO
export RUNNER_IMAGE=$(cd .workshop/ax && ko build --base-import-paths ./cmd/ax-task-runner)
(cd .workshop/ax && go build -o "$REPO_ROOT/bin/ax" ./cmd/ax)

# Deploy the ax-workers WorkerPool, Redis, and ax-server in ax-system
# (patch-ax-v040.py stripped the ClusterRole/ClusterRoleBinding from deploy/ax-server.yaml;
# delete any leftover grant if you applied an unpatched manifest earlier):
kubectl delete clusterrolebinding,clusterrole ax-server --ignore-not-found
scripts/render.sh optional/B-ax/workerpool.yaml.tmpl | kubectl apply -f -
kubectl apply -f .workshop/ax/deploy/redis.yaml
kubectl -n ax-system rollout status deploy/ax-redis --timeout=180s
sed "s|gs://dberkov-gke-dev3/ate-env/|gs://$BUCKET_NAME/ax/|g" .workshop/ax/deploy/ax-server.yaml \
  | (cd .workshop/ax && ko apply -f -)
kubectl -n ax-system rollout status deploy/ax-server --timeout=180s
# Pre-create the ax-workshop atespace and grant ax-server's ServiceAccount editor on it
# (v0.6.0+ enforces OpenFGA authorization by default):
kubectl ate create atespace ax-workshop 2>/dev/null || true
kubectl ate create access-policy -a ax-workshop -f - 2>/dev/null <<'EOF' || true
bindings:
  - role: editor
    members:
      - user:system:serviceaccount:ax-system:ax-server
EOF
kubectl -n ax-system get pods -l workload=ax-worker     # 2 worker pods Running
kubectl ate get workers -n ax-system                    # 2 Ready workers registered with ateapi
```

`.workshop/ax/deploy/ax-server.yaml` を見てみましょう。`ax-server` は、ワークショップのゲートウェイで見たものと同じ `serviceAccountToken`（audience は `api.ate-system.svc`）と `servicedns.podcert.ate.dev/identity` の `ClusterTrustBundle` 射影ボリュームをマウントしています。これにより、TLS 経由で `ateapi` を呼び出し、`atenet-router` 経由でレディネスチェックをルーティングできるようになります。

## 2. Workspace と Task を宣言する

[`optional/B-ax/task.yaml.tmpl`](task.yaml.tmpl) を確認してください。ここには `AGENTS.md` と `hello.sh` をシードする `Workspace`（`demo-workspace`）と、それを `/workspace` にマウントして `/bin/sh hello.sh` を実行し、`ax ssh` が機能するように `debug: true` を設定する `Task`（`demo-task`）が宣言されています。

```bash
scripts/render.sh optional/B-ax/task.yaml.tmpl | ax apply -f -
ax get workspaces -a ax-workshop
ax get tasks -a ax-workshop                # PHASE is Suspended: AX creates tasks asleep by default
```

`ax apply` を実行したとき、なぜ `demo-task` は `Suspended` フェーズで作成されたのでしょうか? この 1 つのコマンドの裏側で、`ax-server` は `ax-workshop` Atespace を作成し、`demo-task` 専用の `ActorTemplate` を生成し（そのゴールデンスナップショットはバックグラウンドで `ax-workers` 上で実行され、`gs://$BUCKET_NAME/ax/` に書き込まれます）、`demo-task` Actor を `SUSPENDED` 状態で作成しました。

また、`ax` を実行する前にポートフォワードを開始していない点にも注目してください。CLI は現在のアクティブな Kubernetes コンテキスト（`ax ctx`）を調べ、`ax-server` へのバックグラウンドポートフォワード（`ax tunnel list`）を自動的に開いてコマンド間で再利用します。

## 3. `kubectl ate` で舞台裏を覗く

タスクをレジュームする前に、`ax-server` がそのために作成した Substrate レコードを確認しましょう:

```bash
kubectl ate get atespaces                                     # ax-workshop is listed next to workshop
kubectl ate get actor-templates -a ax-workshop                # demo-task-tmpl-<8-hex-chars> (GOLDEN TAG set after ~15s)
kubectl ate get actors -a ax-workshop                         # demo-task in ACTOR_STATE_SUSPENDED
TMPL=$(kubectl ate get actor-templates -a ax-workshop -o json | jq -r '.actorTemplates[0].metadata.name')
kubectl ate get actor-template "$TMPL" -a ax-workshop -o yaml
```

生成された `ActorTemplate` を、モジュール 2〜4 で手書きしたものと比較してみてください:

- **名前 (`demo-task-tmpl-HASH`)**: `TaskReconciler`（`internal/controller/reconciler.go`）は、イメージと環境変数をハッシュ化してテンプレート名に組み込みます。AX の `Task` と Substrate の `ActorTemplate` はどちらもイミュータブルであるため（[モジュール 3](../../modules/03-suspend-resume/README.md#templates-are-immutable)）、タスクの仕様を変更するには新しいタスク名を使うか、タスクを削除して再作成する必要があります（`ax delete task …` のあと `ax apply -f …` を実行すると、以前の Actor 状態が破棄され、新しいテンプレートダイジェストが生成されます）。
- **エントリポイント (`/ko-app/ax-task-runner`)**: AX はユーザーの `spec.command` をコンテナのエントリポイントとして直接設定することはしません。代わりに、タスクとワークスペースの YAML を `AX_TASK_YAML` と `AX_WORKSPACES_YAML` 環境変数に注入し、ポート 80 で PID 1 として `ax-task-runner` を起動します（`wakeupProbe: /healthz`、`SetupWorkspace` が完了すると `/readyz` が `200 OK` を返します）。
- **ストレージ (`preferredFidelity: SNAPSHOT_FIDELITY_VOLUMES`, `durableDir: /workspace`)**: AX はモジュール 3 パート B で学んだディスク専用のスナップショットフィデリティを使用します。サスペンド時には `/workspace` のみが GCS に保存され、レジューム時には `ax-task-runner` がコールドブートし、`/workspace/.ax/initialized-workspace` を検出してワークスペースのセットアップをスキップし、復元されたファイルに対してコマンドを開始します。

## 4. レジューム、`ax ssh` での確認、およびサスペンド

タスクを起こして状態を確認しましょう:

```bash
ax resume task demo-task -a ax-workshop
ax get tasks -a ax-workshop                # PHASE: Running, with WORKER-IP assigned
ax describe task demo-task -a ax-workshop  # Conditions: WorkspaceReady=True, Ready=True
```

タスクに `spec.debug: true` が設定されている場合、`ax-task-runner` は `h2c` を使用して [`agent-substrate/env`](../A-env/README.md) のゲスト gRPC サービス（`Process` と `FileSystem`）をポート 80 に多重化します（`internal/metadata/server.go`）。`ax ssh` は `ate-target-actor: ax-workshop/demo-task` gRPC メタデータヘッダーを設定し、`atenet-router` 経由でそれらのサービスに接続します:

```bash
ax ssh demo-task -a ax-workshop -- ls -la /workspace /workspace/.ax
ax ssh demo-task -a ax-workshop -- cat /workspace/AGENTS.md /workspace/run.log
```

`ax-task-runner` はさらに `$AX_METADATA_URL`（`http://127.0.0.1:80`）上でサンドボックス内 HTTP メタデータサーバーも実行しており、エージェントが SDK なしで自身の `Task` や `Workspace` の仕様をイントロスペクションできるようになっています:

```bash
ax ssh demo-task -a ax-workshop -- sh -c 'wget -qO- "$AX_METADATA_URL/metadata/v1alpha1/ax/task"'
ax ssh demo-task -a ax-workshop -- sh -c 'wget -qO- "$AX_METADATA_URL/metadata/v1alpha1/ax/workspaces"'
```

次に `/workspace` にファイルを書き込み、タスクをサスペンドしてワーカーが解放されることを確認し、再度レジュームしてみましょう:

```bash
ax ssh demo-task -a ax-workshop -- sh -c 'echo "saved before sleep" > /workspace/note.txt'
ax suspend task demo-task -a ax-workshop
kubectl ate get actors -a ax-workshop      # demo-task SUSPENDED
kubectl ate get workers -n ax-system       # both ax-workers pods show 0/1000 actors

ax resume task demo-task -a ax-workshop
ax ssh demo-task -a ax-workshop -- cat /workspace/note.txt /workspace/run.log
```

出力にある 2 つの点に注目してください:
1. `/workspace/note.txt` がそのまま残っています（`saved before sleep`）。
2. `/workspace/run.log` に `booted task` 行が **2 行**あります — AX は `SNAPSHOT_FIDELITY_VOLUMES` を使用しているため、レジューム時には `ax-task-runner` がコールドブートし、復元された `/workspace` ディレクトリに対して `spec.command` を再実行します。一方で `/workspace/.ax/initialized-workspace` があることで、`SetupWorkspace` が `AGENTS.md` を上書きするのを防いでいます。

## 5. Git リポジトリのクローンと egress のロックダウン

`Workspace` は、タスクが `WorkspaceReady` を報告する前に Git リポジトリをクローンすることもできます（`spec.git`）。Actor は**デフォルトで egress がすべて拒否**されており（[モジュール 4](../../modules/04-make-it-an-agent/README.md)）、AX はまだ `EgressPolicy` を自動アタッチしないため、GitHub からクローンするタスクには最初のレジューム前に `EgressPolicy` を適用する必要があります。

`ax apply` はタスクを `Suspended` フェーズで作成するため、タスクを適用し、まだスリープしている間に [`optional/B-ax/egress-github.yaml`](egress-github.yaml) をその Actor にアタッチしてからレジュームできます:

```bash
ax suspend task demo-task -a ax-workshop
scripts/render.sh optional/B-ax/git-task.yaml.tmpl | ax apply -f -
source scripts/ate-api.sh
egressctl -a ax-workshop apply -f optional/B-ax/egress-github.yaml --actor=repo-task
ax resume task repo-task -a ax-workshop
ax describe task repo-task -a ax-workshop
ax ssh repo-task -a ax-workshop -- ls -la /workspace/env
```

ここで `git` に追加の CA フラグが不要だった理由を確認しましょう（[ラボ A ステップ 5](../A-env/README.md#5-lock-down-egress-env-sets-no-policy) の `wget --no-check-certificate` との違い）: `egress-github.yaml` は `https` の MITM ルールではなく、ポート 443 上の `tlsPassthrough` ルールを使用しているため、`atenet-egress` は TLS の SNI ホスト名（`github.com`）のみを検査し、暗号化された接続をそのまま転送します。`github.com` が許可され、それ以外のすべてが拒否されることを確認しましょう:

```bash
ax ssh repo-task -a ax-workshop -- sh -c '
  wget -q -T 5 -O /dev/null https://github.com/agent-substrate/env && echo "github.com: reachable" || echo "github.com: FAILED"
  wget -q -T 5 -O /dev/null https://example.com 2>/dev/null && echo "example.com: reachable (should not happen)" || echo "example.com: denied"
'
```

## 6. ダッシュボードで確認する

[モジュール 6](../../modules/06-observe/README.md) と同じシグナルを、`ax-workers` プールと `ax-workshop` Atespace でフィルタリングして使用します（`workshop.env` の `CLUSTER_NAME` が異なる場合は `ate-cluster` を置き換えてください）:

```bash
make prometheus-ui   # http://localhost:9090
```

| 確認項目 | PromQL |
|---|---|
| AX のプール上のワーカー状態 | `max by ("ate.worker.state") ({"ate.workerpool.workers", "ate.workerpool.name"="ax-workers", cluster="ate-cluster"})` |
| `ax-workers` 上の desired ワーカー数と ready ワーカー数 | `{"ate.workerpool.desired_workers", "ate.workerpool.name"="ax-workers", cluster="ate-cluster"}` vs `{"ate.workerpool.ready_workers", "ate.workerpool.name"="ax-workers", cluster="ate-cluster"}` |
| テンプレート全体のサスペンド/レジューム遅延 | `histogram_quantile(0.95, sum by (le, "ate.actor.operation.name") (rate({"ate.actor.lifecycle.operation.duration_bucket", cluster="ate-cluster"}[5m])))` |

Cloud Console → Logging → Logs Explorer では次を実行します:

```
resource.type="k8s_container"
resource.labels.cluster_name="ate-cluster"
resource.labels.namespace_name="ate-system"
"Actor state changed"
jsonPayload."ate.atespace"="ax-workshop"
```

## コードを読む

`.workshop/ax` 内で次を確認してください:

- `internal/controller/reconciler.go`: `TaskReconciler.Reconcile` がどのように `Task` + `Workspace` を `Atespace`、ダイジェスト名付き `ActorTemplate`（`TASK-tmpl-HASH`）、`Actor` へと変換し、`/readyz?check=workspace` をポーリングして `WorkspaceReady` および `Ready` コンディションを設定するかを確認できます。
- `internal/substrate/client.go`: `BuildActorTemplate` — この関数が構築する protobuf `ActorTemplate` と、モジュール 2〜4 で手書きした YAML テンプレートを比較してみてください。
- `internal/metadata/server.go`: `ax-task-runner` がどのように `/healthz`、`/readyz`、`/metadata/v1alpha1/ax/{task,workspaces}`、および（`spec.debug: true` の場合）`github.com/agent-substrate/env/guest` をポート 80 上で `h2c` 経由で提供するかを確認できます。
- `internal/workspace/setup.go`: `SetupWorkspace` — `/workspace` 内でファイル、shallow/full の Git クローン、skills ディレクトリ、および初回実行マーカーファイル（`MarkerName`）がどのように初期化されるかを確認できます。

## クリーンアップ

```bash
ax delete task demo-task -a ax-workshop
ax delete task repo-task -a ax-workshop
ax delete workspace demo-workspace -a ax-workshop
ax delete workspace repo-workspace -a ax-workshop
ax tunnel stop
kubectl ate delete atespace ax-workshop
kubectl delete namespace ax-system --ignore-not-found
```

## 次へ

他のオプションラボについて[モジュール 7 — まとめ](../../modules/07-wrap-up/README.md)に戻ってください。
