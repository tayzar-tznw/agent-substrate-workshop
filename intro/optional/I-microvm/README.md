# オプションラボ I — microVM サンドボックスクラス (45–60 min)

> **クラスタへの影響:** クラスタを変更します。ネストされた仮想化（nested-virt）のノードプール（追加の `c3-standard-4` 1 台、削除するまで課金されます）とクラスタ全体の `SandboxConfig` を追加します。**プールに Taint を設定してください**（ステップ 1）。Taint を設定しない場合、そのノード上で取得された gVisor スナップショットを別の場所でリストアしようとするとクラッシュします。

**目標:** gVisor ではなく Substrate の microVM サンドボックスクラス（`ateworker-microvm`: Cloud Hypervisor 上の Kata ゲスト）で同じエージェントを実行し、分離性、コールドスタート、スナップショットサイズを比較します。

**前提条件:** モジュール 5 の完了（`agent-v3`、`buddy`、ゲートウェイ）、および `make install` で `.workshop/substrate` にクローンされた `SUBSTRATE_REF` の Substrate チェックアウト。microVM はオプトインであり、無条件にインストールされる gVisor よりも多くのセットアップ（`/dev/kvm` を持つノードプール、バケット内の VM アセット、microVM クラス用にビルドされたワーカーイメージ）を必要とします。2026-09-28 時点の GKE クラスタで実行してください。

```bash
source scripts/env.sh    # workshop.env into this shell (bash or zsh): PROJECT_ID, BUCKET_NAME, KO_DOCKER_REPO, …
```

1. **ネストされた仮想化ノードプールを作成し、Taint を設定する。** `--enable-nested-virtualization` によりノードに `/dev/kvm` が公開され、`workshop-pool=microvm` はステップ 3 の WorkerPool が選択するラベルになります。
   ```bash
   gcloud beta container node-pools create microvm --project "$PROJECT_ID" \
     --cluster "$CLUSTER_NAME" --location "$CLUSTER_LOCATION" \
     --machine-type c3-standard-4 --num-nodes 1 --enable-nested-virtualization \
     --node-labels=workshop-pool=microvm \
     --node-taints=ate.dev/sandboxClass=microvm:NoSchedule
   kubectl get nodes -l workshop-pool=microvm      # Ready about 15s after the command returns
   ```
   **この Taint が必要な理由:** gVisor の WorkerPool（`agents`、ラボ H の `conf-workers`、ラボ A およびラボ B のプール）には nodeSelector がなく、`ate.dev/sandboxClass=gvisor:NoSchedule` のみを許容（tolerate）するため、この Taint がないとそれらの Pod もこのノードに配置されてしまいます。ネストされた仮想化 CPU は `vmx` 機能を公開するため、そのノードで取得した gVisor スナップショットを通常のノード上でリストアしようとすると失敗し（`runsc restore … incompatible FeatureSet: missing features: map[vmx:{}]`）、Actor が CRASHED 状態になります。任意のキーではなく `ate.dev/sandboxClass=microvm:NoSchedule` を使用してください。`atelet` DaemonSet は `ate.dev/sandboxClass:NoSchedule` を許容しますが、ノード上に `atelet` がないと `/dev/kvm` デバイスプラグイン（`ate.dev/kvm`）が登録されず、`agents-vm` が `Pending` のままになります。
   リージョンクラスタの場合、`--num-nodes` はゾーンごとのノード数になります。
2. **microVM アセットをステージングし、`SandboxConfig` を適用する。** `ate-setup deploy sandboxconfig --sandbox-classes=microvm` は、cloud-hypervisor、virtiofsd、および Kata ゲストのカーネルと rootfs をダウンロードして専用のアセットバケット（`gs://${BUCKET_NAME}-assets/microvm-assets/`）にアップロードし、`microvm` という名前のクラスタ全体向けの `SandboxConfig` を適用します。`make install` では `--sandbox-classes=gvisor` が渡されるため、ここでアセットバケットを作成し、`atelet` に読み取りアクセス権を付与して、`microvm` の `SandboxConfig` をデプロイします。
   ```bash
   gcloud storage buckets create "gs://${BUCKET_NAME}-assets" --project "$PROJECT_ID" --location "$REGION" --uniform-bucket-level-access
   PROJECT_NUMBER="$(gcloud projects describe "$PROJECT_ID" --format='value(projectNumber)')"
   gcloud storage buckets add-iam-policy-binding "gs://${BUCKET_NAME}-assets" \
     --member="principal://iam.googleapis.com/projects/${PROJECT_NUMBER}/locations/global/workloadIdentityPools/${PROJECT_ID}.svc.id.goog/subject/ns/ate-system/sa/atelet" \
     --role="roles/storage.objectViewer" --condition=None
   (cd .workshop/substrate && GOWORK=off CLOUDSDK_STORAGE_PARALLEL_COMPOSITE_UPLOAD_ENABLED=False go run ./cmd/ate-setup deploy sandboxconfig --sandbox-classes=microvm --storage-bucket-name="$BUCKET_NAME")
   kubectl get sandboxconfigs
   ```
   `.workshop/substrate/manifests/ate-install/sandboxconfig-microvm.yaml.tmpl` の先頭にあるコメントで各フィールドが説明されています。
3. **microVM ワーカープールとテンプレートを作成する。** WorkerPool には Substrate の `ateworker-microvm` ワーカーイメージが必要です（`make install` では `ateworker-gvisor` のみがビルドされています）。`scripts/install-substrate.sh` が gVisor 版をビルドするのと同じ方法でビルドし、[`workerpool.yaml.tmpl`](workerpool.yaml.tmpl)（モジュール 2 のプールに `sandboxClasses: [{name: microvm, configRef: {name: microvm}}]`、ノードプールのラベル、その Taint に対する Toleration を追加したもの）と [`template.yaml.tmpl`](template.yaml.tmpl)（`workshop-agent-vm` に一致する `workerSelector` を持つ `agent-v3`）を適用します。
   ```bash
   export MICROVM_WORKER_IMAGE="$(cd .workshop/substrate && export GOWORK=off KO_DOCKER_REPO KO_DEFAULTPLATFORMS &&
     ver="$(git describe --tags --always --dirty)" &&
     ./hack/run-tool.sh ko build --base-import-paths "--ldflags=-X=go.ate.dev/substrate/internal/version.Version=$ver" ./cmd/ateworker-microvm)"
   scripts/render.sh optional/I-microvm/workerpool.yaml.tmpl | kubectl apply -f -
   kubectl -n workshop get pods -l workload=workshop-agent-vm -o wide     # Running on the microvm node
   scripts/render.sh optional/I-microvm/template.yaml.tmpl | kubectl ate create actor-template -f -
   kubectl ate get actor-template agent-vm-v1 -a workshop -o yaml | grep -A2 goldenTag   # repeat until set (~20s)
   ```
   `diff modules/04-make-it-an-agent/manifests/template.yaml.tmpl optional/I-microvm/template.yaml.tmpl` を実行すると変更点がすべて表示されます。`v0.6.0` 以降では、サンドボックスクラスは `ActorTemplate` ではなく `WorkerPool`（`sandboxClasses`）で選択されるため、`template.yaml.tmpl` は単に `workerSelector` 経由で microVM プールを選択するだけです。`.workshop/substrate/demos/counter/counter-microvm-template.yaml.tmpl` は Substrate 自身のリファレンスです。
4. `agent-vm-v1` 上に Actor を作成し、`buddy` と同じ外部通信（egress）ルールを設定してチャットを実行します。
   ```bash
   kubectl ate create actor vm1 --template=agent-vm-v1 -a workshop
   scripts/egress.sh apply modules/04-make-it-an-agent/manifests/egress-gateway.yaml --actor=vm1
   make forward-gateway
   curl -s localhost:8081/chat/vm1 -d '{"message":"Hi, my name is Sam."}'
   sleep 10; curl -s localhost:8081/chat/vm1 -d '{"message":"What is my name?"}'   # after an idle suspend
   ```
   その後、ワークショップダッシュボードでリストア時間の P95 とスナップショットサイズを gVisor の `agent-v3` と比較します（Substrate チェックアウト内の `docs/metrics/registry/metrics.yaml` に記載されているとおり、`ate.actor.restore.duration` と `atelet.snapshot.size` はどちらも `ate.template.name` を保持し、リストア時間にはサンドボックスクラスのメトリクス属性も含まれるため、ワークショップダッシュボードの「Actor restore P95 by template」タイルと「Snapshot image size P95 by template」タイルに両方が並んで表示されます）。Substrate 自身の「Snapshot Size & QPS」ダッシュボードは gVisor のメモリファイルである `file.name="pages.img"` でフィルタリングしているため、microVM のスナップショット（`memory-ranges`）はそこには表示されません。
5. 考察: より強力な VM 境界は、どのような場合にコールドスタートとセットアップの追加コストに見合うでしょうか？

同じランタイムをローカル（非 GKE）で実験する場合は、`.workshop/substrate/docs/dev/microvm-local.md` で Apple Silicon 上の Lima を使用した kind クラスタの手順を解説しています。
