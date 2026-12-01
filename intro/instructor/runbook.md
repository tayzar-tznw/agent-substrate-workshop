# インストラクター進行手順書（ランブック）

**現在のターゲット:** `SUBSTRATE_REF=v1.0.0`（2026-11-06、クラスタ未検証）。前回のフルクラスタ実行: 2026-11-04、`v1.0.0-rc.2`、GKE `1.37.1-gke.1697000`（Rapid、ゾーンクラスタ、2× `c3-standard-4`）、published インストールモードおよび source インストールモード（実際の Gemini で `make e2e` が合格、オプションラボ A、B、J がクラスタ上でエンドツーエンドで合格）。デフォルトでは `ghcr.io/agent-substrate/substrate`（`v1.0.0`）の公開イメージが使用されます。

## 1 週間前

1. **`SUBSTRATE_REF` の選定**: 一時的な検証用 GCP プロジェクト（参加者のプロジェクトではないもの）に対して、**両方**のインストールモードで `make e2e` に合格する最新のタグまたはコミットを選択します。
   - Published モード（`workshop.env.example` のデフォルト）: `SUBSTRATE_IMAGE_REPO=ghcr.io/agent-substrate/substrate` および `SUBSTRATE_IMAGE_TAG=${SUBSTRATE_REF}` により、`install-substrate.sh` はソースからビルドせずに `ate-setup deploy ate-system --image-repo … --image-tag …` を実行します。
   - Source モード: `workshop.env` で `SUBSTRATE_IMAGE_REPO`/`SUBSTRATE_IMAGE_TAG` を空のままにします。`install-substrate.sh` は `SUBSTRATE_REF` をクローンし、`ate-setup`、`kubectl-ate`、`ateworker-gvisor`、および Envoy データプレーンをソースからビルドします。
   - `make e2e` は `catch-up` + `verify` を通じてすべてのモジュールを実行します（n = 1..7 に対して `scripts/catch-up.sh $n && scripts/verify/$((n-1)).sh`）。ワーカーイメージ（`ateworker-gvisor`）はモードごとに異なるパスから取得されるため、一方のモードでの合格は他方のモードの合格を意味しません。必ず**それぞれ**のモードで最初から最後まで実行してください。（参加者がモジュール 0 で行うように）`bin/` を PATH に通した状態で実行してください（`export PATH="$PWD/bin:$PATH"`）。そうしないと `verify/00` が PATH チェックで失敗します。
   - 検証済みのリファレンスを `workshop.env.example` の `SUBSTRATE_REF` と `app/go.mod`（`cd app && go get go.ate.dev/substrate@REF && go mod tidy`）に設定します。（ゲートウェイ、`egressctl`、およびアイドルサスペンダーが使用する）`ateapipb` は、インストールするコントロールプレーンと同じプロトコルで通信する必要があるためです。
2. **モックパスも実行する**: `MOCK_LLM=true make e2e` を実行し、Gemini に到達できない場合（クォータ超過、制限されたプロジェクト、不安定なネットワークなど。モジュール 4 で参加者に案内するフォールバック）でもワークショップ全体が動作することを確認します。実行後、ゲートウェイにはライブの `MOCK_LLM=true` が残るため、`MOCK_LLM=false make gateway` を実行して Gemini に戻してください。
3. **Substrate とは独立して変動する外部依存関係を確認する:**
   - `GEMINI_MODEL`（`workshop.env.example`、現在は `gemini-3.8-flash`）が引き続き `MODEL_LOCATION`（現在は `global`）で提供されていること。
   - `PROM_FRONTEND_IMAGE`（現在は `gke.gcr.io/prometheus-engine/frontend:v0.15.3-gke.0`）が有効なタグであること。
4. **[kubernetes-sigs/agent-sandbox](https://github.com/kubernetes-sigs/agent-sandbox) のリリースを再確認する。** 自動サスペンド/レジュームや Pod あたりのマルチサンドボックス機能が追加された場合は、[モジュール 1](../modules/01-architecture/README.md) と [モジュール 7](../modules/07-wrap-up/README.md) の比較表を更新してください。
5. **オプションラボ A**（`agent-substrate/env`）および **オプションラボ B**（`google/ax`）について: ピン留めされたコミット（`ENV_REF` および `AX_REF`）と `v1.0.0` パッチ（`optional/A-env/patch-env-v060.py` および `optional/B-ax/patch-ax-v040.py`）が `SUBSTRATE_REF` に対して引き続きビルドでき、単体テストに合格することを確認してください（アップストリームの `main` が `SUBSTRATE_REF` に追いついたらパッチを削除してください）。
   **オプションラボ H**（`moficodes/agent-swarm`、イベント前に公開されている必要があります）について: `go.mod` の Substrate バージョンが正確に `SUBSTRATE_REF` であるコミットを選択してください。その `hack/deploy.sh` は他のバージョンを実行しているクラスタへのデプロイを拒否します。
   **`ko` について**（セットアップとプリフライトのヒントでは `github.com/google/ko@v0.19.1` にピン留めされています）: ピン留めを更新するのは、その `go.mod` の Go バージョンが Cloud Shell の Go バージョン以下のリリースに対してのみにしてください。
6. **参加者のプロジェクトとクラスタをプロビジョニングする。** 各参加者は自身の GCP プロジェクトのオーナーであり、作成時点で以下を備えた素の GKE クラスタを保持します。
   - GKE **1.37+**（ワークショップが検証されている最小バージョン。これより古い場合は `make preflight` が拒否します）。GKE 1.37 はデフォルトで `certificates.k8s.io/v1`（`ClusterTrustBundle` および `PodCertificateRequest`）を提供しており、Substrate `v1.0.0` はこれを直接使用します（`make preflight` は `v1` または `v1beta1` が提供されているかチェックします）。
   - **Workload Identity** および `--managed-otel-scope=COLLECTION_AND_INSTRUMENTATION_COMPONENTS` を指定した**マネージド OpenTelemetry**。
   - **Managed Prometheus** の有効化（`--enable-managed-prometheus`） — モジュール 6 の Prometheus UI はこれを通じて読み取ります。
   - マシンタイプ **`c3-standard-4`**（`C3_CPUS` クォータが利用できない場合は `n2-standard-4 --min-cpu-platform="Intel Ice Lake"` または `n1-standard-4 --min-cpu-platform="Intel Skylake"`。ノード間で Intel と AMD の CPU プラットフォームが混在し、ワーカーをまたぐ gVisor `MEMORY` スナップショットのリストアが壊れるため `e2-*` は**使用しない**でください）、100 GB の `pd-balanced` ブートディスク、2 ノード、**ノードの自動アップグレードなし**、**Spot/プリエンプティブルノードなし**（ワークショップ中のアップグレードや Spot の回収により実行中のワーカーが中断され、まだスナップショットが取られていない状態が失われます）。

   `--managed-otel-scope` は**ベータ**フラグであるため、通常の `gcloud container clusters create` では拒否されます（`unrecognized arguments`）。`gcloud beta` を使用してください（先に `gcloud components install beta` を実行します）。

   GKE では新規顧客が `--release-channel None` でクラスタを作成できなくなっており（`not enrolling clusters in a release channel is now only allowed for existing customers` で作成が失敗します）、リリースチャネルを使用するとノードの自動アップグレードが強制的にオンになります。そのため、1.37 を提供するチャネルを選択し（`gcloud container get-server-config --location us-central1-a --format="yaml(channels)"`、執筆時点では Rapid）、メンテナンス除外（maintenance exclusion）でアップグレードを凍結します。`clusters create` には除外フラグがないため、2 つ目のコマンドとして実行します。`make preflight` は、`--no-enable-autoupgrade` の代わりに有効な `no_minor_or_node_upgrades` 除外を受け入れます。上記の条件を満たすゾーンクラスタの作成コマンドは次のとおりです。
   ```bash
   gcloud services enable container.googleapis.com monitoring.googleapis.com logging.googleapis.com cloudtrace.googleapis.com \
     --project "$PROJECT_ID"
   gcloud beta container clusters create "$CLUSTER_NAME" --project "$PROJECT_ID" --location us-central1-a \
     --release-channel rapid --cluster-version 1.37 \
     --machine-type c3-standard-4 --disk-type pd-balanced --disk-size 100 --num-nodes 2 \
     --workload-pool "$PROJECT_ID.svc.id.goog" --enable-managed-prometheus \
     --managed-otel-scope=COLLECTION_AND_INSTRUMENTATION_COMPONENTS
   # Start must be in the past (or now) for preflight to count it; cover the workshop day with the end.
   gcloud container clusters update "$CLUSTER_NAME" --project "$PROJECT_ID" --location us-central1-a \
     --add-maintenance-exclusion-name workshop-freeze \
     --add-maintenance-exclusion-start "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
     --add-maintenance-exclusion-end "$(date -u -d '+2 days' +%Y-%m-%dT%H:%M:%SZ 2>/dev/null || date -u -v+2d +%Y-%m-%dT%H:%M:%SZ)" \
     --add-maintenance-exclusion-scope no_minor_or_node_upgrades
   ```
   引き続き非登録（unenrolled）クラスタを作成できるプロジェクトでは、代わりに `--release-channel None --no-enable-autoupgrade` を使用して除外設定をスキップできます。
   リージョナルな `--location` を指定した場合、`--num-nodes` はゾーンあたりのノード数になります（2 × 3 ゾーン = 6 ノード）。クラスタのロケーションを各参加者の `workshop.env` に `CLUSTER_LOCATION` として設定してください。

   各参加者に `PROJECT_ID` と `CLUSTER_LOCATION`（上記の例では `us-central1-a`）を送付します。どちらも `workshop.env` に必須です。当日までに参加者が `gcloud auth login` を実行してプロジェクトにアクセスできることを確認してください。

## Qwiklabs エディション（`GKE004` / `GKE005`）

Qwiklabs ハンズオンラボ（`CloudVLab/gcp-devrel-content` の `labs/gke004-kubecon-2026/` および `labs/gke005-agent-substrate-intro/`）では、Terraform が 2 ノードの `n1-standard-4` GKE クラスタ、GCP リソースと Workload Identity IAM（`tf/gcp.tf`）、ダッシュボード（`tf/dashboards.tf`）、およびラボ起動時に `tf/scripts/bootstrap-substrate.sh` を実行するクラスタ内 `substrate-prewarm` Job をプロビジョニングします。そのブートストラッパーはこのリポジトリを `WORKSHOP_REF` でクローンし、ルーターパッチ付きの Agent Substrate `v1.0.0` をインストールし、`ateworker-gvisor` を GKE ノードに事前プルし、`bin/egressctl` をビルドして、`gs://PROJECT_ID-ate/.prewarm/workshop-prewarm.tar.gz`（`bin/{kubectl-ate,ko,egressctl}` + `.workshop/{worker-image,install-complete}`）をアップロードします。

- **開始点と所要時間:** 受講者はセットアップで `.prewarm/workshop-prewarm.tar.gz` を展開し、モジュール 1（**アーキテクチャツアー**）でコントロールプレーンを調査することで、クラスタのプロビジョニングと Substrate のインストールにかかる約 15〜20 分を節約しつつ、`app/cmd/agent/main.go`（`WORKSHOP(module-2)`）は未変更のまま残し、モジュール 1〜7 をハンズオンで実施します。
- **クロスリポジトリの互換性:** Qwiklabs は実行時にこのリポジトリをクローンし、`SUBSTRATE_REF`、`BUCKET_NAME`、`AR_REPO`、`NAMESPACE`、`ATESPACE`、`app/cmd/egressctl`、および `observability/dashboard.json` が Terraform の事前ウォームアップ済み `ate-system` の状態と一致することを期待するため、`make test`（`scripts/test/qwiklabs_test.sh`）でテストし、`qwiklabs/ja.md` と `gcp-devrel-content` の同期を維持してください（また、本番実施前には `WORKSHOP_REF` と Task 1 の `git clone --branch` をイベントタグにピン留めすることを検討してください）。

## 当日

- 自身のクラスタをすでに追いつかせた状態（`make catch-up MODULE=7`）で臨んでください。会場で失敗したステップをデモしたり、参加者の環境が乖離した場合の既知の正常なリファレンスとして使用します。
- [`instructor/troubleshooting.md`](troubleshooting.md) をタブで開いたままにしておきます。
- 会場のネットワークから `make forward-router`、`make forward-gateway`、および `make prometheus-ui` がすべて動作することを確認してください（一部の企業 VPN ではこれらが依存する長時間接続がブロックされます）。これはイベント前に自分のマシンだけでなくゲストネットワークのノート PC からもテストしておく価値があります。

## 時間配分（85 分）とトークトラック

| モジュール | 分 | 伝えること | 遅れている場合の省略案 |
|---|---|---|---|
| 0 セットアップ | 10 | 「話している間にバックグラウンドでインストールが進みます。」 | — |
| 1 アーキテクチャ | 10 | エージェントはほとんどの時間をアイドル状態で過ごす。Actor 対 Pod。CRD 対レコード。 | 講師以外の「周辺の確認」をスキップ |
| 2 Hello actor | 15 | ゴールデンスナップショット = すべての Actor の出発点。作成は低コスト。 | — |
| 3 サスペンド/レジューム | 12 | FULL 対 DATA。ルータがレジュームを隠蔽する。テンプレートはイミュータブル。 | Part B のログ手順 |
| 4 エージェント | 13 | Actor 内にシークレットを置かない。Egress はデフォルト拒否。プレゼンス対認知。 | `egress-open` との比較 |
| 5 高密度集積とアイドル | 10 | Substrate はいつアイドル状態になったかを知らない。フロントドア（ゲートウェイ）が判断する。 | ステップ 4（60 秒の 503 デモ）: 代わりに口頭で説明 |
| 6 オブザーバビリティ | 12 | プラットフォームメトリクス + プロダクトメトリクス。1〜3 分の遅延。 | Logs Explorer の手順 |
| 7 まとめ | 3 | 全員にラボ A（`env`）とラボ B（`google/ax`）を紹介する。 | — |

これは余裕時間なしの 85 分です。あるモジュールが長引いた場合は、次のモジュールを圧縮するのではなく、そのモジュールの「遅れている場合の省略案」を採用してください。特にモジュール 6 は、どれほど早口で話しても Cloud Monitoring の 1〜3 分の遅延を待つ必要があります。

誰かが 2 モジュール以上遅れた場合は、`make catch-up MODULE=CURRENT` を実行してそのまま進んでもらってください。
すべてのモジュール README は前のモジュールの検証済み終了状態（`make verify MODULE=CURRENT-1`）から開始するように書かれており、これはまさに `catch-up.sh CURRENT` が作り出す状態です。

## 終了後

参加者に `make teardown`（クラスタ、バケット、Artifact Registry は保持し、クラスタ内のワークショップ状態のみを削除）またはプロジェクト全体も破棄する場合は `YES=1 scripts/teardown.sh --all`（バケット、Artifact Registry リポジトリ、スナップショット転送サービスアカウント、および `make gcp` が作成したワークショップ Namespace のプロジェクト IAM バインディングも削除）を実行するよう案内してください。Artifact Registry の読み取りアクセス権はワークショップリポジトリのみに付与されているため、プロジェクト内の他のクラスタがイメージのプルを失うことはありません。どちらも GKE クラスタ自体には触れず（`make delete-cluster` は PersistentVolumeClaim とそのディスクを解放した後にクラスタを削除します）、Substrate 自身の `ate-system` Deployment/DaemonSet も削除しません。ただし、**`--all` を実行するとすでに稼働中の Substrate が実際に機能しなくなる状態になります**。source インストールモードではコントロールプレーンとワーカーのイメージが先ほど削除された Artifact Registry リポジトリにあり、`atelet`/`ateapi` にスナップショットの書き込みを許可していた IAM 権限も失われるためです。プロジェクトを完全に削除するのではなく保持し続ける場合、`--all` の後に Substrate を再び使えるようにするにはフルの `make install`（または `make catch-up`）が必要です。
