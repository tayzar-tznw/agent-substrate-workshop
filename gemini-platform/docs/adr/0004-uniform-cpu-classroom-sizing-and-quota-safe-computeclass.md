# 4. 均一 CPU のクラスルームサイジングとクォータセーフな `ComputeClass`

ステータス: accepted

追加ノードへのスケールアップなしに事前プロビジョニング済みの `2× 4-vCPU` GKE `1.37+` クラスタへ直接スケジュールできるよう、ワークショップ全体のランタイムフットプリント（`WorkerPool` `2× 250m CPU / 1Gi`、`sre-gateway` `100m / 128Mi`、`prod-sim/ledger-api` `50m / 64Mi`、`prod-sim/ops-hub` `50m / 64Mi` = 合計 `700m` CPU / `2.25Gi` RAM）をサイジングし、デフォルトで `nodePoolAutoCreation.enabled: false`（オプトインで `ENABLE_COMPUTE_CLASS_AUTOPROVISION=true`）を設定した `ComputeClass/substrate-gvisor` を提供します。

## 背景と根拠

1. **Google Skills（`gcp_medium_extra`）と BYO Codelab の上限**: セルフペースの Codelab ユーザーは `2× c3-standard-4` ノードを作成しますが、Google Skills（`CloudVLab/gcp-devrel-content`）では `8 vCPU` 上限と約 `700 GB` のリージョナル SSD クォータ（Substrate の `500 GiB` Postgres PVC がバインドされるとすでに約 `700 GB` を使用）の制約下で `2× n1-standard-4`（`min_cpu_platform = "Intel Skylake"`、`100 GB pd-balanced`、フォールバックとして CPU ピン留めされた `n2-standard-4`）をプロビジョニングするため、`c3` や `n4` は使用できません。
2. **ワーカー間での `SNAPSHOT_FIDELITY_MEMORY` 復元の維持**: `make preflight` は均一 CPU の GKE `1.37+` ノードプール（`c3-*`、`n4-*`、CPU ピン留めされた `n2-*`、または Skylake ピン留めされた `n1-*`）を受け入れ、ワーカー間のメモリ復元をコールドリスタートにダウングレードさせてしまう `e2-*` の Intel/AMD 混在ノードプールを拒否または警告します。`ComputeClass` のノード自動作成をオプトインにしておくことで、すべての受講者が Qwiklabs でクォータ超過のノードプロビジョニングを引き起こすことなく、実際の `ComputeClass/substrate-gvisor` リソースを適用して検査できます。
