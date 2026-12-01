# オプションラボ G — WorkerPool のオートスケール (30 min)

> **クラスタへの影響:** クラスタ全体に影響（クリーンアップ手順あり）。クラスタ唯一の `external.metrics.k8s.io` APIService を占有し、`agents` に HPA を設定します。[ラボ H](../H-agent-swarm/README.md) の前にクリーンアップを実行してください。

**目標:** 固定の `replicas: 2` ではなく、アイドルサスペンド（モジュール 5）とキャパシティが連携して動作するよう、需要に応じてワーカー数を増減させます。

**前提条件:** モジュール 5 の終了状態（スウォーム、`IDLE_AFTER=3s`）。このラボでは独自の Prometheus を起動するため、モジュール 6 の Managed Prometheus には依存しませんが、動作の監視にはモジュール 6 のダッシュボードを使用します。

これは、[オプションラボ H](../H-agent-swarm/README.md) の agent-swarm が `conf-workers` プール（`manifests/autoscaling.yaml.tmpl`）に対して実行しているのと同じオートスケーラーを、`agents` プール向けに設定したものです。

> **1 つのクラスタで `external.metrics.k8s.io` を提供できるアダプタは 1 つだけです。** このラボはここに prometheus-adapter を登録し、ラボ H の `hack/deploy.sh up` も同様の登録を行います（別のアダプタがすでに保持している場合は実行を拒否します）。ラボは 1 つずつ実施し、先にもう一方のラボのクリーンアップを実行してください。

## 1. WorkerPool はすでにスケーラブルです

WorkerPool CRD には `/scale` サブリソースが組み込まれているため、標準の `HorizontalPodAutoscaler` で Deployment と同様に直接ターゲット指定できます。
```bash
kubectl get crd workerpools.ate.dev -o yaml | grep -A3 subresources
kubectl -n workshop get workerpool agents -o jsonpath='{.status}{"\n"}'   # replicas, readyReplicas, selector
```

## 2. シグナル: ワーカー需要（Worker Demand）

WorkerPool にとって CPU は適切なシグナルではありません。ワーカーの CPU 使用率は、ワーカーを**待っている**リクエストについては何も教えてくれませんが、ワーカーを増やすことで解決するのはまさにその待機リクエストだからです。Substrate は需要の両側面をエクスポートします。

- `ate.worker.state` 別の `ate.workerpool.workers`（ateapi）: 少なくとも 1 つの Actor をホストしているワーカーの数（`partial` または `at_capacity`）。ワークショップのビジー状態のワーカーは `at_capacity` ではなく `partial` として表示されます。この状態は CPU ではなく Actor スロット数（ateworker のデフォルト 1000 のうちの 1 つ）をカウントしているため、両方を合算します。
- `atenet.router.parking.active`（atenet-router）: ルータでワーカーを待って待機中（parked）のリクエスト数（モジュール 5 の 60 秒パーキングバジェット）。それぞれが 1 つのシートを必要とし、ワークショップのワーカーには 1 シートがあります（CPU 上限 1、Actor あたり 1 CPU）。

したがって、**需要（ワーカー数）= ビジーワーカー数 + ceil(待機中リクエスト数 / ワーカーあたりのシート数)** となります。HPA のターゲットはレプリカあたり 1 であるため、2〜4 の範囲でまさにその数のワーカーを要求します。

## 3. Prometheus、prometheus-adapter、HPA のインストール

`autoscaling.yaml.tmpl` は、`atenet-router` と `ate-api-server` を 5 秒ごとにスクレイプする小規模な Prometheus（Managed Prometheus でも動作しますが、取り込み遅延により HPA の反応が 1 分遅れます）、1 つの外部ルール（上記の計算式である `workshop_worker_demand`）を持つ prometheus-adapter、および HPA をデプロイします。APIService は別ファイルになっており、最後に適用します。バックエンドが準備できていない状態で APIService を適用すると、クラスタ全体の API ディスカバリが壊れるためです。
```bash
scripts/render.sh optional/G-hpa-workerpool/autoscaling.yaml.tmpl | kubectl apply -f -
kubectl -n workshop rollout status deploy/workshop-prometheus deploy/workshop-prometheus-adapter --timeout=180s
scripts/render.sh optional/G-hpa-workerpool/autoscaling-apiservice.yaml.tmpl | kubectl apply -f -
kubectl get apiservice v1beta1.external.metrics.k8s.io        # AVAILABLE True after ~30s
kubectl get --raw /apis/external.metrics.k8s.io/v1beta1/namespaces/workshop/workshop_worker_demand | jq '.items[].value'
kubectl -n workshop get hpa agents                           # TARGETS n/1, not <unknown>
```
最初の約 30 秒間に `kubectl describe hpa agents` で `FailedGetExternalMetric` イベントが発生するのは想定内です。Prometheus が何かをスクレイプする前にアダプタが応答するためです。`TARGETS` に数値が表示されると発生しなくなります。

## 4. 負荷をかける
```bash
kubectl -n workshop get hpa agents -w &     # stop it with `kill %1` when you're done
CONCURRENCY=4 make load
```
2 台のワーカーに対して同時に 4 つのチャットを送ると、2 つの Actor がワーカーを取得し、残りの 2 つがルータで待機し、需要は 4 に跳ね上がります。バーストから約 15〜30 秒以内にプールが拡張され、新しいワーカーはすべてテンプレートのゴールデンスナップショットから起動するため、スケールアウトしてもモジュール 2 で学んだウォームスタートの仕組みは変わりません。負荷テストの「==> status codes」サマリーを、モジュール 6 で固定 2 ワーカーに対して実行した際の結果と比較してみてください。

ダッシュボードでも同じ様子を確認できます。状態別の `ate.workerpool.workers`（モジュール 6）、および `{"ate.workerpool.desired_workers", "ate.workerpool.name"="agents", cluster="ate-cluster"}`（`CLUSTER_NAME` が異なる場合は `ate-cluster` を置き換えてください）を確認してください。負荷が止まると、ゲートウェイは 3 秒以内にすべての Actor をアイドルサスペンドし、需要は 0 に下がり、HPA の 2 分間のスケールダウンウィンドウの後にプールは 2 に縮小します。

## 注目すべきポイント
- **アイドルサスペンドとオートスケーリングは 1 つのループの両輪です。** アイドルサスペンドは既存のワーカー上のシートを解放し、HPA はシートが不足したときにワーカーを追加します。アイドルサスペンド（`IDLE_AFTER=0s`）がなければ、一度でも会話したすべての Actor がシートを占有し続け、需要が下がらず、プールは `maxReplicas` に張り付いたままになります。
- **ノード容量も `maxReplicas` に追従する必要があります。** モジュール 5 のオーバーサブスクリプションの教訓はノードにも当てはまります。4 ワーカー × 250m CPU / 1Gi リクエストはワークショップの 2 台のノードに収まりますが、`maxReplicas` をさらに増やすにはクラスタオートスケーリングまたはより大きなノードプールが必要になり、そうでなければ新しいワーカーは `Pending` のままになります。
- **ルータは共有されています。** `atenet.router.parking.active` には Atespace ラベルがないため、他のプール（ラボ A の `ate-env`、ラボ B の `ax-workers`、ラボ H の `conf-workers`）向けに待機中のリクエストもここでの需要としてカウントされます。

## クリーンアップ
上記のディスカバリと同様の理由から、APIService を最初に削除します。
```bash
scripts/render.sh optional/G-hpa-workerpool/autoscaling-apiservice.yaml.tmpl | kubectl delete -f - --ignore-not-found
scripts/render.sh optional/G-hpa-workerpool/autoscaling.yaml.tmpl | kubectl delete -f - --ignore-not-found
kubectl -n workshop patch workerpool agents --type merge -p '{"spec":{"replicas":2}}'
```

## 次へ
[モジュール 7 — まとめ](../../modules/07-wrap-up/README.md) に戻り、残りのオプションラボを確認してください。
