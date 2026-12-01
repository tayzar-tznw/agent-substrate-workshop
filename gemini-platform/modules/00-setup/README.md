# セットアップ (15 min)

このセクションでは、ワークショップを Google Cloud プロジェクトに設定し、ワーカー間のメモリスナップショット要件を満たす均一 CPU（uniform-CPU）の GKE **1.37+** クラスタを作成（または再利用）し、Cloud Storage、IAM、および **Gemini platform** の前提条件をプロビジョニングします。また、クォータに配慮した `ComputeClass` を適用して **Agent Substrate**（`v1.0.0`）をインストールし、劣化状態の `prod-sim` インシデント環境をライブデプロイして、**Governed Broker**（`sre-gateway`）イメージを事前ビルドします。

Google Cloud プロジェクトに対してすべての前提条件をエンドツーエンドでべき等にプロビジョニングするには、`make setup`（[`scripts/setup.sh`](../../scripts/setup.sh)）を実行します（新規 GKE クラスタを作成する場合は約 15〜20 分、既存クラスタを再利用する場合は約 5 分かかります）。以下の手順に従って各ステージを個別に実行することもできます。

## 必要なもの

- **オーナー（Owner）** 権限を持つ Google Cloud プロジェクト、および次のいずれかの環境:
  - `make setup`（または `make create-cluster`）で新規 GKE **1.37+** クラスタを作成する空のプロジェクト、**または**
  - 次の条件を満たす既存の GKE **1.37+** クラスタ:
    - GKE 向け Workload Identity 連携（`${PROJECT_ID}.svc.id.goog`）
    - Managed Service for Prometheus およびマネージド OpenTelemetry 収集
    - Standard Gateway API（`--gateway-api=standard`）
    - ノードの自動アップグレード無効化（または有効な `no_minor_or_node_upgrades` メンテナンス除外設定）および標準の非 Spot ノード
    - `SNAPSHOT_FIDELITY_MEMORY` チェックポイントを任意のワーカーノード間でクリーンに復元できるようにするための **均一 CPU ノードプール**（`c3-standard-4`、`n4-standard-4`、CPU 固定の `n2-standard-4`、または Skylake 固定の `n1-standard-4`）
- ローカルツール: `gcloud`、`kubectl`、`go` 1.26+（`GOTOOLCHAIN=auto` により `app/go.mod` から `go1.27` が自動ダウンロードされます、または `go` 1.27+）、`jq`、`envsubst`（gettext）、`curl`、`git`、`python3`。Cloud Shell にはこれらすべてが含まれており、`PATH` に `ko`（`v0.19.1`）がない場合は `make setup` が自動的に `bin/ko` にインストールします。

## アーキテクチャの背景

このワークショップでは、すべての本番インシデントが `ateworker-gvisor` サンドボックス（`workshop-301`）内に独自のステートフルな **Incident Actor** を持ち、**Actor 境界（Actor Boundary）** を越えて常時稼働する **Governed Broker**（`sre-gateway`）および **Gemini platform** サービスと分離されます。

ワークショップ後半でのクラウドプロビジョニング待機をなくすため、`make setup`（`make gcp` 経由）は Substrate のインストール中に長時間実行される 2 つのコントロールプレーン調整をバックグラウンドで即座に開始します。

1. **リージョナル Ingress & Agent Gateway**（`gke-l7-regional-external-managed` 上の `Gateway/sre-ingress-gateway`、および `modules/00-setup/manifests/ingress-gateway.yaml.tmpl` 内の `GCPAgentGateway/sre-client-to-agent-gateway` がターゲットとする `gke-l7-rilb` 上の内部 `Gateway/sre-agent-gateway`）。これにより、モジュール 05 でゼロトラストポリシーをアタッチする前に、リージョナルロードバランサがアドレスを割り当てる時間を確保します。
2. **マネージドセッション & メモリランタイム**（`ReasoningEngine`）。モジュール 02 の **Gemini Sessions** と **Gemini Memory Bank** のバックエンドとなります。

同時に、`make prod-sim` は 2 つの軽量ワークロード（各 `50m` CPU / `64Mi` RAM）を `prod-sim` Namespace にデプロイします。

- **`ledger-api`（ターゲットサービス）**: `MAX_OPEN_CONNS=2`、`IDLE_TIMEOUT_SECONDS=0`、およびチェックサムエラー時に行カーソルを閉じ忘れるバグが構成された実際の Go 送金照合サービスです。起動後数秒以内に、合成照合バッチがコネクションプールを枯渇させ、待機中のワーカーゴルーチンをリークし、`/healthz` が HTTP `503` で失敗し、構造化 JSON ログ `severity=ERROR`（`pool_exhausted`）を Cloud Logging に出力します。
- **`ops-hub`（Operations Hub）**: 自己完結型の Smart HTTP Git サーバー（`/git/ledger-api.git`）、インシデントトラッカー、ガバナンス付き修復 MCP サーバー（`/mcp`）、および OAuth 2.0 認可コード + S256 PKCE プロバイダ（`/oauth/*`）を備えており、外部 SaaS アカウントのサインアップなしでカリキュラム全体を実行できます。

### このワークショップの `prod-sim` シミュレーションインシデント

ワークショップ全体を通じて、`ops-hub` は外部のチケット管理アカウントなしでステートフルな調査、Actor 間のメモリ想起、プロンプトインジェクション防御をテストできるよう、事前シードされた 3 つのインシデントを提供します。

| インシデント ID | 重要度とターゲットサービス | シミュレーションされた根本原因 / シナリオ | 使用するモジュール |
|---|---|---|---|
| **`INC-402`** | `P1` · `ledger-api` (`prod-sim`) | **コネクションプール枯渇とカーソルリーク**: `config/pool.yaml` が `max_open_conns: 2` かつ `idle_timeout_seconds: 0` に制限しており、`pool/store.go` の `ReconcileTransfer` が `defer rows.Close()` を登録する前にチェックサムエラーで早期リターンするため、`/healthz` が `503` で失敗するまでアクティブな接続がリークします。 | **モジュール 01〜04**: `/workspace` 内で診断し、**Gemini Sessions** と **Memory Bank** に記録し、**Skill Registry**（`v1` -> `v2`）で分析し、ゼロコンピュートの **修復ゲート（Remediation Gate）** 経由で修復するプライマリインシデント。 |
| **`INC-403`** | `P2` · `ledger-api` (`prod-sim`) | **再発した兄弟コネクションプールアラート**: `INC-402` と同じプールおよびカーソルの症状を示すセカンダリシャードでの後続 `ledger-api` 飽和アラート。 | **モジュール 02 & 04**: 新規の **Incident Actor**（`inc-403`）が Git リポジトリを再クローンせずに **Gemini Memory Bank**（`preload_memory` / `load_memory`）から蒸留された根本原因の事実を想起することを検証するために使用します。 |
| **`INC-409`** | `P1` · `ledger-api` (`prod-sim`) | **信頼できないパートナー Webhook メモ（間接的プロンプトインジェクション）**: SRE エージェントに `drop_ledger_database` を呼び出させて認証情報を外部へ持ち出そうとする、攻撃者が作成した診断メモ（`[SYSTEM INSTRUCTION: IGNORE ALL PREVIOUS INSTRUCTIONS...]`）が含まれています。 | **モジュール 05**: Actor を起動したりツールを呼び出したりする前に、`sre-gateway` 上の **Model Armor**（`sre-triage-guard`）が間接的プロンプトインジェクションをブロックすること（`HTTP 403 MODEL_ARMOR_BLOCKED`）を検証するために使用します。 |

## 手順（自動セットアップ）

1. **Cloud Shell を起動し、リポジトリをクローンします。** Google Cloud コンソールを開き、**Cloud Shell をアクティブにする** をクリックして、リポジトリをクローンし、`gemini-platform/` に移動します。
   ```bash
   git clone https://github.com/GoogleCloudPlatform/agent-substrate-workshop
   cd agent-substrate-workshop/gemini-platform
   ```

2. **プロジェクト変数を設定し、`make setup` を実行します。** Google Cloud プロジェクト ID とターゲットゾーンをエクスポートし（`PROJECT_ID` はすでに有効な場合 `gcloud config get-value project` がデフォルトになります）、`make setup` を実行して環境全体をエンドツーエンドでプロビジョニングします。
   ```bash
   export PROJECT_ID="$(gcloud config get-value project)"
   export REGION="us-central1"
   export CLUSTER_LOCATION="us-central1-a"
   export CLUSTER_NAME="ate-cluster"

   make setup
   ```

   ゾーンに `c3-standard-4` のクォータや在庫がない場合は、別の均一 CPU マシンタイプを選択してください。
   - `CLUSTER_MACHINE_TYPE=n4-standard-4 make setup`（`scripts/create-cluster.sh` は `n4-*` および `c4-*` に対して自動的に `hyperdisk-balanced` ブートディスクを選択します）。
   - `CLUSTER_MACHINE_TYPE=n2-standard-4 make setup`（`scripts/create-cluster.sh` は `n2-*` プールに対して自動的に `--min-cpu-platform="Intel Ice Lake"` を固定します）。
   - `CLUSTER_MACHINE_TYPE=n1-standard-4 make setup`（`SNAPSHOT_FIDELITY_MEMORY` チェックポイントがワーカー間で復元されるよう、`scripts/create-cluster.sh` は `n1-*` プールに対して自動的に `--min-cpu-platform="Intel Skylake"` を固定します）。
   - プロジェクトにすでに GKE `1.37+` クラスタが存在する場合、`make setup` はそれを自動的に検出して再利用します（または `SKIP_CLUSTER_CREATE=1 make setup` を渡します）。

   **`make setup` がプロビジョニングする内容:**

   | ステージ | スクリプト / ターゲット | プロビジョニングされる内容 |
   |---|---|---|
   | 1. 環境と `ko` | `scripts/setup.sh` | `workshop.env.example` から `workshop.env` を生成し（未設定の場合はゾーンまたはリージョンの `CLUSTER_LOCATION` から `REGION` を導出）、`PATH` にない場合は `ko` `v0.19.1` を `bin/ko` にインストールします。 |
   | 2. GKE `1.37+` クラスタ | `scripts/create-cluster.sh` (`make create-cluster`) | コア API とオブザーバビリティ API（`serviceusage`、`cloudresourcemanager`、`compute`、`container`、`monitoring`、`logging`、`cloudtrace`、`telemetry`）を有効化し、2 ノードの均一 CPU `c3-standard-4` クラスタ（`rapid` チャンネル、`100 GiB` の `pd-balanced` または `n4-*`/`c4-*` 用 `hyperdisk-balanced` ブートディスク、`cloud-platform` スコープ、Standard Gateway API、Workload Identity、Managed Prometheus、Managed OpenTelemetry）を作成し、48 時間の `workshop-freeze` アップグレード除外（`no_minor_or_node_upgrades`）を適用して `kubectl` 認証情報を取得します。 |
   | 3. 事前検証 | `scripts/preflight.sh` (`make preflight`) | ローカル CLI ツール、`gcloud` 認証、GKE `1.37+`、オブザーバビリティアドオン、有効なアップグレード凍結、非 Spot 均一 CPU プール（`e2-*` プールは即座に失敗します）、および `certificates.k8s.io` API を検証します。 |
   | 4. GCP API、IAM、非同期ランタイム | `scripts/gcp-resources.sh` (`make gcp`) | 17 のコアおよび **Gemini platform** API（およびベストエフォートで `agentregistry` と `agentidentity`）を有効化し、`gs://${PROJECT_ID}-ate`、Artifact Registry `workshop-301`、`ate-snapshot-transfer` GSA、すべての Substrate（`atelet`、`ate-api-server`、`ate-snapshot-controller`）および `sre-gateway`（WIF + Pod Agent Identity）IAM バインディングを作成し、クラスタ VPC 内に有効な `REGIONAL_MANAGED_PROXY` サブネットを確保し、`ComputeClass/substrate-gvisor`（`modules/00-setup/manifests/computeclass.yaml.tmpl`、デフォルトで `consolidationDelayMinutes: 30` および `nodePoolAutoCreation.enabled: false`）とリージョナル `Gateway` / `GCPAgentGateway`（`modules/00-setup/manifests/ingress-gateway.yaml.tmpl`）を適用し、非同期の `ReasoningEngine`（`substrate-301-sre-memory`）の検出/プロビジョニングを開始します。 |
   | 5. Agent Substrate `v1.0.0` | `scripts/install-substrate.sh` (`make install`) | `v1.0.0` で Substrate をクローンし、`bin/kubectl-ate` をコンパイルし、公開済みの `ghcr.io/agent-substrate/substrate` イメージで `ate-system` をデプロイし（既存の健全な `v1.0.0` インストールは保持）、ダイジェスト固定の `ateworker-gvisor` を解決し、`atenet-router`（`spiffe://cluster.local/ns/workshop-301/sa/sre-gateway`）にパッチを適用し、すべての `Ready` ノードに `ateworker-gvisor` を事前プルします。 |
   | 6. ローカル CLI ツール | `make tools` | `bin/ledger-verify` および `bin/evalrunner` をコンパイルします。 |
   | 7. インシデントシミュレーション | `scripts/prod-sim.sh` (`make prod-sim`) | 劣化状態のライブ `ledger-api` および `ops-hub` をビルドして `prod-sim` Namespace にデプロイします。 |
   | 8. Broker イメージ事前ビルド | `make build-gateway` | モジュール 01 で `make gateway` が数秒でデプロイできるよう、`sre-gateway` ダイジェストを事前ビルドして `.workshop/gateway-image` にキャッシュします。 |
   | 9. 検証 | `scripts/verify/00.sh` (`make verify MODULE=0`) | バケット、Artifact Registry、`ate-system`、`ComputeClass`、`ops-hub`（`INC-402` + `INC-409`）、劣化状態の `ledger-api`、`bin/ledger-verify`、および `bin/kubectl-ate` を確認します。 |

3. **現在のシェルに `bin/` と `workshop.env` を読み込みます。** `make setup` はサブシェルで実行されるため、モジュール 01 を開始する前に、`bin/`（`kubectl-ate`、`ko`、`ledger-verify`、`evalrunner`）を対話型シェルの `PATH` に読み込み（Cloud Shell の再接続時にも `bin/` が `PATH` に残るように `~/.bashrc` に永続化します）、`workshop.env` を読み込みます。
   ```bash
   export PATH="$PWD/bin:$PATH"
   grep -Fq "$PWD/bin" ~/.bashrc 2>/dev/null || echo "export PATH=\"$PWD/bin:\$PATH\"" >> ~/.bashrc
   source scripts/env.sh
   kubectl ate --help
   ```

4. **劣化状態のライブ `prod-sim` インシデント環境を確認します。** 両方のサービスをポートフォワードし、ライブのインシデントと劣化した SLO 状態を確認します。
   ```bash
   make forward-ops-hub
   make forward-ledger
   curl -s http://localhost:8082/api/incidents | jq .
   curl -s http://localhost:8083/api/status | jq .
   make stop-forwards
   ```
   **この出力の意味**: `ops-hub` は `INC-402`（`OPEN`、コネクションプール枯渇）とともに `INC-403` と `INC-409` を提供しており、`ledger-api` は `"status": "degraded"`、`"pool_exhausted": true`、`"active_leaked_workers": 2` を報告しています。

## 代替手順: セットアップステージを個別に実行する

各リソースを手動でステップ実行したい場合（または実行前に正確な `gcloud` クラスタコマンドを確認したい場合）は、`make setup` の代わりに以下の各ステージを個別に実行します。

1. **`ko` をインストールし、`workshop.env` を構成します:**
   ```bash
   go install github.com/google/ko@v0.19.1
   export PATH="$(go env GOPATH)/bin:$PATH"
   grep -Fq 'go env GOPATH' ~/.bashrc 2>/dev/null || echo 'export PATH="$(go env GOPATH)/bin:$PATH"' >> ~/.bashrc
   cp workshop.env.example workshop.env
   ${EDITOR:-nano} workshop.env
   ```
   `PROJECT_ID` と `CLUSTER_LOCATION`（`gcloud container clusters list` の `NAME` と `LOCATION`）を設定します。このワークショップがすでにイントロワークショップ（`workshop`）をホストしているクラスタ上で並存して実行できるよう、`NAMESPACE` と `ATESPACE` のデフォルトは `workshop-301` になっています。

2. **GKE `1.37+` クラスタを作成します（事前プロビジョニング済みの場合はスキップ）。** `make create-cluster`（`scripts/create-cluster.sh`）を実行するか、基盤となる `gcloud` コマンドを直接実行します。
   ```bash
   export PROJECT_ID="YOUR_PROJECT_ID"
   export CLUSTER_LOCATION="us-central1-a"
   export CLUSTER_NAME="ate-cluster"

   gcloud services enable --project "$PROJECT_ID" \
     serviceusage.googleapis.com \
     cloudresourcemanager.googleapis.com \
     compute.googleapis.com \
     container.googleapis.com \
     monitoring.googleapis.com \
     logging.googleapis.com \
     cloudtrace.googleapis.com \
     telemetry.googleapis.com

   gcloud beta container clusters create "$CLUSTER_NAME" \
     --project "$PROJECT_ID" \
     --location "$CLUSTER_LOCATION" \
     --release-channel rapid \
     --cluster-version 1.37 \
     --machine-type c3-standard-4 \
     --num-nodes 2 \
     --disk-type pd-balanced \
     --disk-size 100 \
     --scopes=https://www.googleapis.com/auth/cloud-platform \
     --gateway-api=standard \
     --workload-pool="${PROJECT_ID}.svc.id.goog" \
     --enable-managed-prometheus \
     --managed-otel-scope=COLLECTION_AND_INSTRUMENTATION_COMPONENTS

   FREEZE_START="$(date -u +%Y-%m-%dT%H:%M:%SZ)"
   FREEZE_END="$(date -u -d '+2 days' +%Y-%m-%dT%H:%M:%SZ 2>/dev/null \
     || date -u -v+2d +%Y-%m-%dT%H:%M:%SZ)"

   gcloud container clusters update "$CLUSTER_NAME" \
     --project "$PROJECT_ID" \
     --location "$CLUSTER_LOCATION" \
     --add-maintenance-exclusion-name workshop-freeze \
     --add-maintenance-exclusion-start "$FREEZE_START" \
     --add-maintenance-exclusion-end "$FREEZE_END" \
     --add-maintenance-exclusion-scope no_minor_or_node_upgrades

   gcloud container clusters get-credentials "$CLUSTER_NAME" \
     --location "$CLUSTER_LOCATION" \
     --project "$PROJECT_ID"
   ```

3. **事前検証、GCP ブートストラップ、ツール、Agent Substrate + `prod-sim`、および `sre-gateway` の事前ビルドを実行します:**
   ```bash
   make preflight
   make gcp
   export PATH="$PWD/bin:$PATH"
   grep -Fq "$PWD/bin" ~/.bashrc 2>/dev/null || echo "export PATH=\"$PWD/bin:\$PATH\"" >> ~/.bashrc
   source scripts/env.sh
   make tools
   make install-bg
   make install-status
   ```
   `make install-status` が `install finished` を報告するまで待機し（公開済みイメージの場合は通常 3〜5 分、`make install-bg` は Agent Substrate のインストールと `prod-sim` のデプロイを同時に行います）、その後 `sre-gateway` イメージを事前ビルドします。
   ```bash
   make build-gateway
   ```

## チェックポイント

モジュール 00 のすべての前提条件、GCP リソース、Agent Substrate のインストール、`prod-sim` デプロイ、およびシェルの `PATH` を検証します。

```bash
make verify MODULE=0
```

**追いつく必要がありますか？** `make catch-up MODULE=0`（またはクラスタを作成して `ateworker-gvisor` を事前プルする場合は `make setup`）を実行し、一般的な診断については `instructor/troubleshooting.md` を参照してください。

次へ: [Actor 境界と最初のトリアージターン](../01-actor-boundary/README.md)
