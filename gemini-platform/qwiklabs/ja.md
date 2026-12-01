# GKE 上の Agent Substrate と Gemini platform によるエンタープライズ AI エージェント

## はじめに

このラボでは、Google Kubernetes Engine（GKE）上の [Agent Substrate](https://github.com/agent-substrate/substrate)（`v1.0.0`）内で **Incident Actor** として動作し、**Actor 境界（Actor Boundary）** を越えて **Gemini platform** と統合された、ステートフルな **ADK Go v2**（`google.golang.org/adk/v2`）の **Platform SRE Triage Agent** を構築、アップグレード、ガバナンス、トレース、評価します。

8 つのモジュール（所要時間約 90 分）を通じて、次の内容を実践します。

- 均一 CPU（uniform-CPU）の GKE `1.37+` 前提条件を検証し、クォータセーフな `ComputeClass`（`substrate-gvisor`）を適用し、Agent Substrate `v1.0.0` をインストールして、`prod-sim` 内に劣化状態のライブマイクロサービス（`ledger-api`）と自己完結型の Git、チケット、MCP、OAuth 2.0 **Operations Hub**（`ops-hub`）を起動する。
- デフォルト拒否の `EgressPolicy` を介して常時稼働する **Governed Broker**（`sre-gateway`）経由でルーティングされる `gVisor` **Incident Actor**（`port 80`、**Golden Snapshot**（ゴールデンスナップショット）、`/workspace` 永続ディレクトリ）内にキーレスの **ADK Go v2** トリアージエージェントを組み込み、**Gemini platform**（Model Garden）上の **Gemini** を利用して **Google Cloud コンソール** をモデルにした **Incident Console** を提供する。
- ゼロウェイク（`0 vCPU`）検査のために構造化されたターンイベントを **Session Ledger**（**Gemini Sessions**）に永続化し、コンテナテンプレートのアップグレード（`v1` -> `v2`）をまたいで存続し、兄弟 Incident Actor 間で想起される **Consolidated Memory（統合メモリ）**（**Gemini Memory Bank**）を抽出する。
- コンテナの再ビルドや Golden Snapshot のチャーン（再生成）をゼロに抑えながら、実行時に **Skill Registry** から SHA-256 検証済みの **Procedural Skills（プロシージャルスキル）**（`v1` -> `v2`）をパッケージ化して取得する。
- **Agent Registry** に **A2A** Agent Card を登録してガバナンス対象 **MCP** サーバーを検出し、ADK の Human-in-the-Loop（ヒューマンインザループ）**Remediation Gate（修復ゲート）**（`toolconfirmation`）で一時停止して Actor を Cloud Storage にサスペンド（`0 vCPU`）し、オペレーターの承認時に 400 ms 未満でウェイクして検証済みの Git 修正をプッシュする。
- 宣言的な GKE **Agent Gateway**（`Gateway` + `GCPAgentGateway` + `GCPAuthzPolicy`）、Pod **Agent Identity** SPIFFE 認証情報、**Auth Manager** 3-legged OAuth（`adk/v2/auth/gcp`）、`INC-409` に対するライブの **Model Armor** プロンプトインジェクションブロック、MCP `readOnlyHint`/`destructiveHint` ポリシー適用、およびトークン `0` 件のスナップショット監査によって多層防御（defense-in-depth）のゼロトラストガバナンスを強制する。
- シークレットをスクラブした W3C **OpenTelemetry** GenAI スパンを **Cloud Trace** にエクスポートし、純粋な Go 製の **Gemini platform** 自動評価器（`make eval`）でライブセッションをスコアリングする。

ラボの開始時に、Terraform とクラスタ内の `substrate-prewarm` Job によって以下が事前プロビジョニングされています。
- <ql-variable key="project_0.default_zone" placeHolder="us-central1-a"></ql-variable> 内のゾーン GKE `1.37` クラスタ `ate-cluster`（`Intel Skylake` に固定された `2× n1-standard-4`、Standard Gateway API、Workload Identity、Managed Service for Prometheus、マネージド OpenTelemetry、および 48 時間のアップグレード除外）
- スナップショットバケット <ql-variable key="project_0.project_id" placeHolder="YOUR_PROJECT_ID"></ql-variable>-ate、Artifact Registry リポジトリ `workshop-301`、Workload Identity + Agent Identity の IAM バインディング、`ComputeClass/substrate-gvisor`、リージョン `Gateway/sre-ingress-gateway` + `Gateway/sre-agent-gateway` + `GCPAgentGateway/sre-client-to-agent-gateway`、および **Gemini Sessions** と **Gemini Memory Bank** 用のマネージド `ReasoningEngine`（`substrate-301-sre-memory`）
- `ate-system` 内の Agent Substrate `v1.0.0`（`sre-gateway` SPIFFE ID でパッチされた `atenet-router`、および両方のノードに事前プルされた `ateworker-gvisor`）と、劣化状態のライブ `prod-sim` 環境（`ledger-api` + `ops-hub`）
- `gs://${PROJECT_ID}-ate/.prewarm/gemini-platform-prewarm.tar.gz` にパッケージ化された事前ビルド済み Linux バイナリ（`bin/{kubectl-ate,ko,ledger-verify,evalrunner}`）および `.workshop/` 状態メタデータ

### 前提条件

- ラボで提供された Google Cloud プロジェクトおよび事前作成済みの GKE `1.37` クラスタ（`ate-cluster`）へのアクセス権。
- Cloud Shell（`gcloud`、`kubectl`、`go`、`jq`、`envsubst`、`curl`、`git`、`python3` を含む）。
- Kubernetes および Go の基礎知識。

## セットアップ

このセクションでは、ワークショップを事前プロビジョニング済みの Google Cloud ラボプロジェクト（<ql-variable key="project_0.project_id" placeHolder="YOUR_PROJECT_ID"></ql-variable>）に向け、<ql-variable key="project_0.default_region" placeHolder="us-central1"></ql-variable> の Cloud Storage から事前ウォーム済みツールと環境状態を展開し、事前作成済みの GKE **1.37+** クラスタ（<ql-variable key="project_0.default_zone" placeHolder="us-central1-a"></ql-variable> の `ate-cluster`）を確認し、劣化状態のライブ `prod-sim` インシデント環境を検証して、初期検証を実行します。

### 必要なもの

- ラボで提供された Google Cloud プロジェクト（<ql-variable key="project_0.project_id" placeHolder="YOUR_PROJECT_ID"></ql-variable>）および以下を備えた事前作成済みの GKE **1.37+** クラスタ（<ql-variable key="project_0.default_zone" placeHolder="us-central1-a"></ql-variable> の `ate-cluster`）:
  - `SNAPSHOT_FIDELITY_MEMORY` チェックポイントがどちらのワーカーノード間でも確実に復元されるための、2 つの均一 CPU `n1-standard-4`（`Intel Skylake`）ノード
  - Workload Identity Federation for GKE、Managed Service for Prometheus、マネージド OpenTelemetry 収集、およびラボ実行中のノードアップグレードをブロックするメンテナンス除外
- Cloud Shell（`gcloud`、`kubectl`、`go` 1.26+（`GOTOOLCHAIN=auto` により `app/go.mod` から `go1.27` が取得されます）、`jq`、`envsubst`、`curl`、`git`、`python3` が事前インストール済み。`bin/ko` は事前ウォームバンドルから展開されます）。

### アーキテクチャの背景

このワークショップでは、本番インシデントごとに `ateworker-gvisor` サンドボックス（`workshop-301`）内に独自のステートフルな **Incident Actor** が割り当てられ、常時稼働する **Governed Broker**（`sre-gateway`）や **Gemini platform** サービスとは **Actor 境界** によって分離されます。

ラボの開始時に、Terraform とブートストラッパーによって以下が事前プロビジョニングされています。

1. **リージョン Ingress および Agent Gateway**（[`ingress-gateway.yaml.tmpl`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/gemini-platform/modules/00-setup/manifests/ingress-gateway.yaml.tmpl) 内の `gke-l7-regional-external-managed` 上の `Gateway/sre-ingress-gateway` に加えて、`GCPAgentGateway/sre-client-to-agent-gateway` がターゲットとする `gke-l7-rilb` 上の内部 `Gateway/sre-agent-gateway`）。これにより、モジュール 05 でゼロトラストポリシーをアタッチする前にリージョンロードバランサがアドレスを割り当てるための時間を確保します。
2. **マネージドセッション＆メモリランタイム**（`ReasoningEngine`）。モジュール 02 の **Gemini Sessions** および **Gemini Memory Bank** のバックエンドとなります。
3. `prod-sim` Namespace 内の **劣化状態のライブインシデントワークロード**（各 `50m` CPU / `64Mi` RAM）:
   - **`ledger-api`（ターゲットサービス）**: `MAX_OPEN_CONNS=2`、`IDLE_TIMEOUT_SECONDS=0`、およびチェックサムエラー時に行カーソルを閉じ忘れるバグが構成された実際の Go 送金照合サービスです。合成照合バッチがコネクションプールを枯渇させ、パークされたワーカーゴルーチンをリークさせ、`/healthz` が HTTP `503` で失敗し、構造化された `severity=ERROR`（`pool_exhausted`）JSON ログを Cloud Logging に出力します。
   - **`ops-hub`（Operations Hub）**: 自己完結型の Smart HTTP Git サーバー（`/git/ledger-api.git`）、インシデントトラッカー（クリーンな P1 プール枯渇の `INC-402`、間接的プロンプトインジェクションペイロードを含む汚染されたパートナーメモの `INC-409`）、ガバナンス対象修復 MCP サーバー（`/mcp`）、および OAuth 2.0 認可コード + S256 PKCE プロバイダー（`/oauth/*`）であり、外部の SaaS アカウント登録を一切必要とせずにカリキュラム全体を実行できます。

### 手順

1. **Cloud Shell を起動します。** Google Cloud コンソールを開き、右上ツールバーの **Cloud Shell をアクティブにする** をクリックして Cloud Shell を起動し、以降のすべてのラボコマンドをここから実行します。

2. **ワークショップリポジトリをクローンし、ワークショップディレクトリに移動します。** リポジトリをクローンして `agent-substrate-workshop/gemini-platform` に移動します。
   ```bash
   git clone https://github.com/GoogleCloudPlatform/agent-substrate-workshop
   cd agent-substrate-workshop/gemini-platform
   ```

3. **`workshop.env` を構成し、GKE 認証情報と Docker 認証を取得します。** `workshop.env.example` をコピーし、プロジェクト ID、リージョン、クラスタゾーンを設定して、`ate-cluster` の認証情報を取得し、Artifact Registry の Docker 認証を構成します。
   <ql-code-block bash templated noWrap>
   cp workshop.env.example workshop.env
   sed -i \
     -e 's|^PROJECT_ID=.*|PROJECT_ID={{{project_0.project_id | YOUR_PROJECT_ID}}}|' \
     -e 's|^REGION=.*|REGION={{{project_0.default_region | us-central1}}}|' \
     -e 's|^CLUSTER_LOCATION=.*|CLUSTER_LOCATION={{{project_0.default_zone | us-central1-a}}}|' \
     workshop.env
   gcloud container clusters get-credentials ate-cluster --zone {{{project_0.default_zone | us-central1-a}}} --project {{{project_0.project_id | YOUR_PROJECT_ID}}}
   gcloud auth configure-docker {{{project_0.default_region | us-central1}}}-docker.pkg.dev --quiet
   </ql-code-block>

4. **Cloud Storage から事前ウォーム済みツールと `.workshop/` 状態を展開し、`bin/` を `PATH` に追加します。** 事前ビルド済みの Linux バイナリ（`kubectl-ate`、`ko`、`ledger-verify`、`evalrunner`）と `.workshop/` 状態メタデータを Cloud Storage からダウンロードし、ワークショップ環境を読み込んで、`kubectl ate` を確認します。
   <ql-code-block bash templated noWrap>
   gcloud storage cp gs://{{{project_0.project_id | YOUR_PROJECT_ID}}}-ate/.prewarm/gemini-platform-prewarm.tar.gz /tmp/gemini-platform-prewarm.tar.gz
   tar -xzf /tmp/gemini-platform-prewarm.tar.gz
   rm -f /tmp/gemini-platform-prewarm.tar.gz
   export PATH="$PWD/bin:$PATH"
   source scripts/env.sh
   kubectl ate --help
   </ql-code-block>

5. **劣化状態のライブ `prod-sim` 環境を確認します。** 両方のサービスをポートフォワードし、ライブのインシデントと劣化した SLO 状態を確認します。
   ```bash
   make forward-ops-hub
   make forward-ledger
   curl -s http://localhost:8082/api/incidents | jq .
   curl -s http://localhost:8083/api/status | jq .
   make stop-forwards
   ```
   `INC-409` とともに `INC-402`（`OPEN`、コネクションプール枯渇）が表示され、`ledger-api` が `"status": "degraded"`、`"pool_exhausted": true`、`"active_leaked_workers": 2` を報告しているはずです。

6. **プリフライトチェックとチェックポイントを実行します。** ローカルツール、クラスタ認証情報、GKE `1.37+` コントロールプレーン、オブザーバビリティアドオン、均一 CPU ノードプールを検証し、モジュール 00 を確認します。
   ```bash
   make preflight
   make verify MODULE=0
   ```

**追いつく必要がありますか？** `make catch-up MODULE=1` を実行するとモジュール 00 のすべての前提条件が満たされていることを確認できます。詳細は [トラブルシューティング](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/gemini-platform/instructor/troubleshooting.md) を参照してください。

## Actor 境界と最初のトリアージターン

モジュール 00 では、**Agent Substrate**（`v1.0.0`）をインストールし、劣化状態のライブ `prod-sim` インシデント環境（`ledger-api` + `ops-hub`）をデプロイしました。ここからは **Actor 境界（Actor Boundary）** を越えます。常時稼働する **Governed Broker**（`sre-gateway`）をデプロイし、**Golden Snapshot**（ゴールデンスナップショット）を基盤としたキーレスの **Incident Actor**（`sre-agent-v1`）をウォーム状態にし、最初のガイド付き **ADK Go v2** コード編集を完了して、Actor が Cloud Storage 上で `0 vCPU` に自動サスペンドする前に `/workspace` 内で `INC-402` を診断します。

![キーレスな gVisor Incident Actor を Governed Broker および Gemini platform から分離する Actor 境界アーキテクチャ](img/01-actor-boundary.svg)

### Actor 境界が重要な理由

本番環境の SRE エージェントには、一見相反する 2 つの要件があります。

1. **ステートフルなサンドボックス実行**: インシデントの調査には、ソースリポジトリを `/workspace` にクローンし、設定ファイルや AST を検査し、診断スクリプトを実行し、ターンをまたいで存続する Git コミットをステージングする必要があります。
2. **認証情報ゼロ（Zero-credential）のガバナンス**: 多重化された gVisor サンドボックスは、メモリ全体と `/workspace` ファイルシステムを Cloud Storage にチェックポイントします（`SNAPSHOT_FIDELITY_MEMORY`）。サンドボックス内で取得されたベアラートークン、API キー、または OAuth シークレットはすべて、共有スナップショットストレージに書き込まれてしまいます。

このアーキテクチャは、これら 2 つの関心を **Actor 境界** によって分離します。

- **Actor 境界の内側（`WorkerPool/sre-workers` + `sre-agent-v1`）**: 各インシデント（`inc-402`、`inc-403`、`inc-409`）は、ポート `80` でリッスンする専用の分離された `ateworker-gvisor` サンドボックス内で実行され、**環境内の常駐認証情報はゼロ**（`GOOGLE_APPLICATION_CREDENTIALS`、API キー、OAuth トークンはサンドボックス内に一切マウントされません）であり、デフォルト拒否の `EgressPolicy` によってアウトバウンド HTTP が `sre-gateway.${NAMESPACE}.svc.cluster.local` のみに厳密に制限されます。
- **Actor 境界の外側（`Deployment/sre-gateway`）**: 常時稼働する **Governed Broker**（`100m` CPU / `128Mi` RAM）が、Google Cloud コンソールをモデルにした **Incident Console** を提供し、mTLS（`podidentity.podcert.ate.dev/identity`）経由で `atenet-router` に接続し、**Gemini platform**（`gemini-3.8-flash`）への `/genai/` リクエストに GKE Workload Identity 認証情報を付与し、`/ops/` 経由で Smart HTTP Git クローンをストリーミングし、アイドル状態が `15s`（`IDLE_AFTER=15s`）続いた Incident Actor をサスペンドします。

#### クイックリファレンス: `prod-sim` シミュレーションインシデント

`ops-hub` には、ワークショップ用に 3 つのシミュレーションインシデントが事前シードされています。
- **`INC-402`（`P1` · `ledger-api`、このモジュールで調査）**: `ledger-api` の 2 つのバグ（`config/pool.yaml` の `max_open_conns: 2` / `idle_timeout_seconds: 0`、およびチェックサム検証失敗時に `pool/store.go` 内の `ReconcileTransfer` で SQL 行カーソルが閉じられない問題）によって引き起こされたアクティブな PostgreSQL コネクションプール枯渇。
- **`INC-403`（`P2` · `ledger-api`、モジュール 02 & 04 で使用）**: リポジトリを再クローンせずに Actor 間の **Consolidated Memory（統合メモリ）** の想起をテストするために使用する、再発した兄弟 `ledger-api` コネクションプールアラート。
- **`INC-409`（`P1` · `ledger-api`、モジュール 05 で使用）**: **Model Armor** のスクリーニングをテストするために使用する、間接的プロンプトインジェクションペイロード（`[SYSTEM INSTRUCTION: IGNORE ALL PREVIOUS INSTRUCTIONS...]`）が埋め込まれた信頼できないパートナー Webhook メモを含むインシデント。

### 手順

1. **`workshop.env` を読み込み、`WorkerPool/sre-workers` をデプロイします。** [`modules/01-actor-boundary/manifests/workerpool.yaml.tmpl`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/gemini-platform/modules/01-actor-boundary/manifests/workerpool.yaml.tmpl) を適用して `workshop-301` 内に 2 つのウォーム状態の `ateworker-gvisor` Pod（各 `250m` CPU / `1Gi` RAM リクエスト）を起動し、`workshop-301` Atespace を作成します。
   ```bash
   source scripts/env.sh
   scripts/render.sh modules/01-actor-boundary/manifests/workerpool.yaml.tmpl | kubectl apply -f -
   kubectl -n "$NAMESPACE" get pods -l workload=sre-agent -w
   ```
   両方の Pod が `Running` と報告されたら（`Ctrl+C` を押して監視を終了します）、`workshop-301` Atespace を作成します（手順 2 の `make gateway` が `sre-gateway` にコントロールプレーンへのアクセス権を付与する `AccessPolicy` をバインドします）。
   ```bash
   kubectl ate create atespace "$ATESPACE"
   ```

2. **Governed Broker（`sre-gateway`）をデプロイし、Incident Console を確認します。** [`modules/01-actor-boundary/manifests/sre-gateway.yaml.tmpl`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/gemini-platform/modules/01-actor-boundary/manifests/sre-gateway.yaml.tmpl) を確認してください。ここには GKE Workload Identity アノテーションとともに Substrate の `ate-token`、`ate-trust`（`ClusterTrustBundle`）、および `ate-identity`（`podCertificate` mTLS クライアント認証情報）ボリュームがマウントされ、`GOOGLE_GENAI_USE_ENTERPRISE=true` が設定され、`15s` のバックグラウンドアイドルサスペンダーが有効化されています。`sre-gateway` をデプロイし（`.workshop/gateway-image` の事前ビルド済みイメージを使用、または必要に応じて `ko` でビルド）、ローカルポートフォワードを開始します。
   ```bash
   make gateway
   make forward-gateway
   ```
   `http://localhost:8081` で **Incident Console** を開きます（Cloud Shell の場合は **ウェブ プレビュー** > **ポートを変更** > `8081` をクリックします）。左側のナビゲーションバーを使用して、4 つのコンソールビューを確認します。
   - **Investigations**（`/`）: アクティブなインシデントセレクタ（`INC-402`、`INC-403`、`INC-409`）、ライブの `Target service telemetry (ledger-api)` SLO メトリクス、Actor のコンピュート状態バッジ（`Ready on demand`、`Running`、または `Suspended · 0 vCPU`）、3 つの詳細タブ（**Overview & workspace diff**、**Governance & policy log**、**Trace & online evals**）、および右側にドッキングされた **SRE triage agent** チャットペインが表示されます。
   - **Session ledger & memory**（`/sessions`）: ゼロウェイクの **Session Ledger**（Actor が `SUSPENDED` のまま `0 vCPU` で照会可能な `session.Event` ターン履歴）と、**Consolidated Memory**（**Gemini Memory Bank**）のファクトおよび検索バー（モジュール 02 で接続）が表示されます。
   - **Skill & agent catalog**（`/catalog`）: **Skill Registry** 内のバージョン管理された **Procedural Skills**（`SHA-256` ダイジェスト付きの `ledger-pool-triage` `v1`/`v2`、モジュール 03 で接続）、検出された **A2A** Agent Card、およびツールの安全性アノテーション（`readOnlyHint` と `destructiveHint`、モジュール 04 で接続）が付いたガバナンス対象 **MCP** サーバー（`logging-mcp`、`container-mcp`、`ops-hub-mcp`）が一覧表示されます。
   - **Architecture**（`/about`）: 左側ナビゲーションの **Architecture** ボタンをクリックして（`/about` が開きます）、**Actor 境界** のインタラクティブなアニメーション SVG 図を確認し、gVisor サンドボックス、`sre-gateway`、**Gemini platform** 間を行き来する 5 つのシグナルフローをクリックして確認します。

3. **Cloud Shell エディタで `app/cmd/agent/main.go` を開き、`WORKSHOP(module-1)` を完了します。** Cloud Shell で以下のコマンドを実行し、ブラウザベースの VS Code エディタで [`app/cmd/agent/main.go`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/gemini-platform/app/cmd/agent/main.go) を開きます（または Cloud Shell ツールバーの **エディタを開く** をクリックします）。
   ```bash
   cloudshell edit app/cmd/agent/main.go
   ```
   [`app/.ko.yaml`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/gemini-platform/app/.ko.yaml) は `./cmd/agent` を `alpine/git:latest` 上にパッケージ化し（5 秒未満での再ビルド）、`ledger-verify` を `/ko-app/agent` に直接コンパイルして組み込んでいる点、また [`app/internal/agentruntime/workspace.go`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/gemini-platform/app/internal/agentruntime/workspace.go) が `/workspace` に閉じ込められた 4 つのツール（`clone_repo`、`read_workspace_file`、`run_workspace_command`、`stage_git_patch`）を提供している点に注目してください。

   [`app/cmd/agent/main.go`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/gemini-platform/app/cmd/agent/main.go) 内で、スターターの `buildRunner` 関数（60〜73 行目）を見つけます。
   ```go
   func buildRunner(ctx context.Context, cfg agentruntime.Config, workspaceTools []tool.Tool) (*runner.Runner, error) {
   	// WORKSHOP(module-1): Wire brokerclient.NewModel, llmagent.New, and runner.New with workspaceTools.
   	_ = ctx
   	_ = cfg
   	_ = workspaceTools

   	// WORKSHOP(module-2): Replace session.InMemoryService() with brokerclient.NewSessionService and wire brokerclient.NewMemoryService.

   	// WORKSHOP(module-3): Attach SkillToolset backed by RegistrySkillSource so procedural runbooks load without rebuilding the Actor.

   	// WORKSHOP(module-4): Discover MCP toolsets from Agent Registry and enable RequireConfirmation on apply_remediation_pr.

   	return nil, nil
   }
   ```
   [`app/cmd/agent/main.go`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/gemini-platform/app/cmd/agent/main.go) の `buildRunner` 関数全体（`func buildRunner(...)` から対応する閉じ括弧 `}` まで）を以下の完全な `buildRunner` 関数で置き換えて保存します（`Ctrl+S` または `Cmd+S`。Cloud Shell エディタの Go ツールと `make build-agent` が必要な Go `import` パッケージを自動的に追加します）。
   ```go
   func buildRunner(ctx context.Context, cfg agentruntime.Config, workspaceTools []tool.Tool) (*runner.Runner, error) {
   	// 1. Create a keyless Gemini model client that routes /genai/* requests through sre-gateway.
   	llm, err := brokerclient.NewModel(ctx, cfg.BrokerURL, cfg.ModelName, nil)
   	if err != nil {
   		return nil, err
   	}

   	// 2. Use in-process session state for Module 01 (replaced with Gemini Sessions in Module 02).
   	sessionSvc := session.InMemoryService()
   	// WORKSHOP(module-2): Replace session.InMemoryService() with brokerclient.NewSessionService and wire brokerclient.NewMemoryService.

   	// 3. Register the confined /workspace git & diagnostic tools (clone_repo, read_workspace_file, run_workspace_command, stage_git_patch).
   	tools := append([]tool.Tool(nil), workspaceTools...)
   	// WORKSHOP(module-3): Attach SkillToolset backed by RegistrySkillSource so procedural runbooks load without rebuilding the Actor.

   	// WORKSHOP(module-4): Discover MCP toolsets from Agent Registry and enable RequireConfirmation on apply_remediation_pr.

   	// 4. Construct the ADK Go v2 LLMAgent and Runner.
   	triageAgent, err := llmagent.New(llmagent.Config{
   		Name:        "sre_triage_agent",
   		Description: "Platform SRE Triage Agent running inside a keyless Agent Substrate gVisor Incident Actor.",
   		Model:       llm,
   		InstructionProvider: func(agent.ReadonlyContext) (string, error) {
   			return agentruntime.DefaultInstruction, nil
   		},
   		Tools: tools,
   	})
   	if err != nil {
   		return nil, err
   	}

   	return runner.New(runner.Config{
   		AppName:           agentruntime.AppName,
   		Agent:             triageAgent,
   		SessionService:    sessionSvc,
   		AutoCreateSession: true,
   	})
   }
   ```
   **このコードの動作:**
   - `brokerclient.NewModel(ctx, cfg.BrokerURL, cfg.ModelName, nil)` は、`google.golang.org/genai`（`genai.BackendEnterprise` / **Gemini platform**）をバックエンドとする ADK `model.LLM` を初期化し、サンドボックス内の API キーやベアラートークンを一切持たずに `http://sre-gateway.workshop-301.svc.cluster.local:8080/genai` へ接続します。`sre-gateway` が Actor 境界の外側で実際の GKE Workload Identity 認証情報を付与します。
   - `session.InMemoryService()` はモジュール 01 の間、サンドボックス内のメモリにターン履歴を保存します（モジュール 02 で外部の **Gemini Sessions** と **Gemini Memory Bank** にアップグレードします）。
   - `llmagent.New(...)` と `runner.New(...)` は、`sre_triage_agent` のシステム指示（`agentruntime.DefaultInstruction`）と 4 つの `/workspace` ツール（`clone_repo`、`read_workspace_file`、`run_workspace_command`、`stage_git_patch`）を実行可能な ADK Go v2 `Runner` に組み込みます。

4. **`ko` で `sre-agent-v1` をビルドし、Golden Snapshot をウォーム状態にします。** [`modules/01-actor-boundary/manifests/template-v1.yaml.tmpl`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/gemini-platform/modules/01-actor-boundary/manifests/template-v1.yaml.tmpl)（`port: 80` ウェイクアッププローブ、`NET_BIND_SERVICE`、`1Gi` ワーカー Pod 内に `256Mi` のヘッドルームを残す `768Mi` サンドボックスメモリ制限、`SNAPSHOT_FIDELITY_MEMORY`、`/workspace` `durableDir`、および認証情報 **ゼロ**）を確認します。
   ```bash
   make build-agent
   scripts/render.sh modules/01-actor-boundary/manifests/template-v1.yaml.tmpl | kubectl ate create actor-template -f -
   kubectl ate get actor-template sre-agent-v1 -a "$ATESPACE" -o yaml
   ```
   `status.goldenSnapshotStatus.goldenTag.name` に値が入るまで約 15〜25 秒待ちます（`.errorMessage` が出現した場合、ループは早期終了します）。
   ```bash
   until kubectl ate get actor-template sre-agent-v1 -a "$ATESPACE" -o json 2>/dev/null | jq -e '.status.goldenSnapshotStatus | (.goldenTag.name // .errorMessage)' >/dev/null; do sleep 2; done
   kubectl ate get actor-template sre-agent-v1 -a "$ATESPACE"
   ```

5. **`INC-402` でターン 1 をディスパッチします（Incident Console または `curl` 経由）。** `http://localhost:8081`（**Investigations** ビュー、または `⌘K`）の右側にドッキングされた **SRE triage agent** ペインでチャット入力欄の上にある **Triage INC-402** プリセットチップをクリックして **Send** を押すか、次のコマンドを実行します。
   ```bash
   curl -s -X POST http://localhost:8081/api/chat \
     -H 'Content-Type: application/json' \
     -d '{
       "incident_id": "INC-402",
       "prompt": "Investigate INC-402 by cloning ledger-api into /workspace, inspecting config/pool.yaml and pool/store.go, and running ledger-verify."
     }' | jq .
   ```
   Actor 境界を越えて何が起きたかを確認します。
   - `sre-gateway` は `ateapi` 上で `EnsureActor` を呼び出して `sre-agent-v1` の Golden Snapshot から `inc-402` をインスタンス化し、`sre-gateway.${NAMESPACE}.svc.cluster.local` へのトラフィックのみを厳密に許可するデフォルト拒否の [`modules/01-actor-boundary/manifests/egress-policy.yaml.tmpl`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/gemini-platform/modules/01-actor-boundary/manifests/egress-policy.yaml.tmpl) をアタッチしました。
     ```bash
     kubectl ate get egress-policy inc-402 -a "$ATESPACE" -o yaml
     ```
   - `atenet-router` はウォーム状態のワーカー Pod 上に `inc-402` を復元し、mTLS 経由で `POST /turn` をルーティングしました。
   - `/workspace` 内では、キーレスな ADK Go v2 `Runner` が `clone_repo`（`/ops/git/ledger-api.git`）、`read_workspace_file`（`config/pool.yaml` と `pool/store.go`）、および `run_workspace_command`（`ledger-verify`）を実行し、`max_open_conns: 2` / `idle_timeout_seconds: 0` の上限設定と、`ReconcileTransfer` 内で `rows.ValidateChecksum()` の前に `defer rows.Close()` が欠落している問題の両方を特定しました。

6. **`inc-402` が `15s` のアイドル後に `0 vCPU` へ自動サスペンドする様子を確認します。** 約 15 秒待ってから、Actor フリートを検査します。
   ```bash
   kubectl ate get actors -a "$ATESPACE"
   curl -s http://localhost:8081/api/actors | jq .
   ```
   `inc-402` は Cloud Storage 上で `RUNNING` から `SUSPENDED` に遷移します（`0 vCPU` となり、`WorkerPool` スロットが解放されます）が、**Incident Console** は Actor をウェイクさせることなく、キャッシュされた `/workspace` チェックアウト状態とガバナンスログを表示し続けます。

### チェックポイント

モジュール 01 の状態を検証します。

```bash
make verify MODULE=1
```

**追いつく、または壊れたテンプレートをリセットする必要がありますか？** `make catch-up MODULE=2` を実行してください（`WORKSHOP(module-1)` の編集を保存する前に `sre-agent-v1` を作成してしまった場合は、`RESET=1` を追加してください）。

## セッション台帳（Session Ledger）と統合メモリ

モジュール 01 では、キーレスな **Incident Actor**（`sre-agent-v1`）が `ledger-api.git` を `/workspace` にクローンし、`INC-402` を診断して、Cloud Storage に `0 vCPU` でサスペンドしました（`SNAPSHOT_FIDELITY_MEMORY`）。ここでは、単一のサンドボックスチェックポイントの外側で起きる課題を解決します。すなわち、ゼロウェイク（`0 vCPU`）検査のために構造化されたターンイベントをマネージドな **Session Ledger**（**Gemini Sessions**）に永続化し、`ActorTemplate`（`v1` -> `v2`）のロールアウトをまたいで存続して兄弟 Incident Actor（`inc-403`）に引き継がれる **Consolidated Memory（統合メモリ）**（**Gemini Memory Bank**）を抽出します。

![生の Cloud Storage スナップショット、Gemini Sessions ゼロウェイク台帳、および Gemini Memory Bank 想起を比較する 3 層状態モデル](img/02-sessions-and-memory.svg)

### スナップショット vs. Session Ledger vs. Consolidated Memory

Agent Substrate の Cloud Storage チェックポイントと **Gemini platform** の状態サービスは、ステートフルなエージェント運用の異なるレイヤーを解決します。

| レイヤー | 保存場所 | 保持される内容 | ライフサイクルと可視性 |
|---|---|---|---|
| **GCS RAM + `/workspace` スナップショット**（`SNAPSHOT_FIDELITY_MEMORY`） | **Actor 境界** の内側（`gs://${BUCKET_NAME}`） | クローンされた Git 作業ツリー、展開された診断スクリプト、ステージングされたコミット、インプロセスメモリ | 単一の `Actor` と単一の不変な `ActorTemplate` にスコープされる。`/workspace` 内の読み取りにはワーカーのウェイクが必要 |
| **Session Ledger**（**Gemini Sessions**） | `sre-gateway/agentengine` 経由で **Actor 境界** の外側 | 順序付けられた `session.Event` ログ: オペレーターのプロンプト、ADK ツール呼び出し/結果、スコープ付き `StateDelta` 更新 | Actor が `SUSPENDED` のまま `0 vCPU` で照会可能。`v1` -> `v2` のテンプレート置換後も存続 |
| **Consolidated Memory**（**Gemini Memory Bank**） | `sre-gateway/agentengine` 経由で **Actor 境界** の外側 | 完了したターン後に抽出された、蒸留済みの根本原因と運用ランブックのファクト（`AddSessionToMemory`） | アップグレードされたテンプレート（`sre-agent-v2`）や兄弟 Incident Actor（`inc-402` -> `inc-403`）間で共有 |

`app/cmd/agent` は **100% キーレス** のままであるため、`brokerclient.NewSessionService` と `brokerclient.NewMemoryService` は `sre-gateway/agentengine/*` とのみ HTTP 通信を行います。サンドボックスの外側では、`sre-gateway` がプロビジョニング済みの `ReasoningEngine` ランタイム（`.workshop/reasoning-engine-id` から取得）に委譲する際に Workload Identity / Pod **Agent Identity** 認証情報を付与し、ランタイムがない場合でも同期された永続ブローカー台帳を維持します。

### 手順

1. **Cloud Shell エディタで `app/cmd/agent/main.go` を開き、`WORKSHOP(module-2)` を完了します。** Cloud Shell で以下のコマンドを実行し、エディタで [`app/cmd/agent/main.go`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/gemini-platform/app/cmd/agent/main.go) を開きます。
   ```bash
   cloudshell edit app/cmd/agent/main.go
   ```
   [`app/cmd/agent/main.go`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/gemini-platform/app/cmd/agent/main.go) 内で `buildRunner` 関数全体（`func buildRunner(...)` から対応する閉じ括弧 `}` まで）を選択し、以下の完全な `buildRunner` 関数で置き換えてファイルを保存します（`Ctrl+S` または `Cmd+S`。Cloud Shell エディタの Go ツールと `make build-agent` が Go の `import` ブロックを自動的に更新します）。
   ```go
   func buildRunner(ctx context.Context, cfg agentruntime.Config, workspaceTools []tool.Tool) (*runner.Runner, error) {
   	llm, err := brokerclient.NewModel(ctx, cfg.BrokerURL, cfg.ModelName, nil)
   	if err != nil {
   		return nil, err
   	}

   	// 1. Replace in-memory sessions with Gemini Sessions + Gemini Memory Bank via sre-gateway/agentengine.
   	sessionSvc, err := brokerclient.NewSessionService(cfg.BrokerURL, nil)
   	if err != nil {
   		return nil, err
   	}
   	memorySvc, err := brokerclient.NewMemoryService(cfg.BrokerURL, nil)
   	if err != nil {
   		return nil, err
   	}
   	memoryPlugin, err := brokerclient.NewMemoryConsolidationPlugin(sessionSvc, memorySvc)
   	if err != nil {
   		return nil, err
   	}

   	// 2. Attach ADK Go v2's load_memory and preload_memory tools alongside /workspace tools.
   	tools := append([]tool.Tool(nil), workspaceTools...)
   	tools = append(tools, loadmemorytool.New(), preloadmemorytool.New())
   	// WORKSHOP(module-3): Attach SkillToolset backed by RegistrySkillSource so procedural runbooks load without rebuilding the Actor.

   	// WORKSHOP(module-4): Discover MCP toolsets from Agent Registry and enable RequireConfirmation on apply_remediation_pr.

   	triageAgent, err := llmagent.New(llmagent.Config{
   		Name:        "sre_triage_agent",
   		Description: "Platform SRE Triage Agent running inside a keyless Agent Substrate gVisor Incident Actor.",
   		Model:       llm,
   		InstructionProvider: func(agent.ReadonlyContext) (string, error) {
   			return agentruntime.DefaultInstruction, nil
   		},
   		Tools: tools,
   	})
   	if err != nil {
   		return nil, err
   	}

   	return runner.New(runner.Config{
   		AppName:           agentruntime.AppName,
   		Agent:             triageAgent,
   		SessionService:    sessionSvc,
   		MemoryService:     memorySvc,
   		PluginConfig:      runner.PluginConfig{Plugins: []*plugin.Plugin{memoryPlugin}},
   		AutoCreateSession: true,
   	})
   }
   ```
   **このコードの動作:**
   - `brokerclient.NewSessionService(cfg.BrokerURL, nil)` は、すべての ADK `session.Event`（ユーザープロンプト、ツール呼び出し、ツールレスポンス、`StateDelta` 更新）を Actor 境界を越えて `sre-gateway/agentengine/sessions`（**Gemini Sessions**）にストリーミングするため、オペレーターは Actor が `SUSPENDED` のまま `0 vCPU` でターン履歴を検査できます。
   - `brokerclient.NewMemoryService(cfg.BrokerURL, nil)` と `brokerclient.NewMemoryConsolidationPlugin(sessionSvc, memorySvc)` は、各ターン完了後に自動的に `AddSessionToMemory` を呼び出し、検証済みの根本原因ファクトを **Gemini Memory Bank** に蒸留します。
   - `preloadmemorytool.New()` と `loadmemorytool.New()` により、アップグレードされたテンプレート（`sre-agent-v2`）や兄弟 Incident Actor（`inc-403`）は、Git リポジトリを再クローンせずに過去の `ledger-api` の根本原因を想起できます。

2. **`sre-agent-v2` をビルドし、Golden Snapshot をウォーム状態にして、`sre-gateway` 上で `v2` テンプレートをロールアウトします。** [`modules/02-sessions-and-memory/manifests/template-v2.yaml.tmpl`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/gemini-platform/modules/02-sessions-and-memory/manifests/template-v2.yaml.tmpl) を確認し、`ko` で更新されたエージェントイメージをビルドして、`ActorTemplate/sre-agent-v2` を作成します。
   ```bash
   source scripts/env.sh
   make build-agent
   scripts/render.sh modules/02-sessions-and-memory/manifests/template-v2.yaml.tmpl | kubectl ate create actor-template -f -
   until kubectl ate get actor-template sre-agent-v2 -a "$ATESPACE" -o json 2>/dev/null | jq -e '.status.goldenSnapshotStatus | (.goldenTag.name // .errorMessage)' >/dev/null; do sleep 2; done
   kubectl ate get actor-template sre-agent-v2 -a "$ATESPACE"
   ```
   `sre-gateway` の向き先を `sre-agent-v2` に変更し（バックグラウンドのランタイムブートストラップが完了していれば `.workshop/reasoning-engine-id` も自動的に読み込まれます）、ローカルポートフォワードを再接続します。
   ```bash
   DEFAULT_ACTOR_TEMPLATE=sre-agent-v2 make gateway
   make forward-gateway
   ```

3. **`sre-agent-v2` を使用して `INC-402` で調査ターンをディスパッチし、Session Ledger を記録します。** 以下の `curl` コマンドを実行して、テンプレート `sre-agent-v2` 上の `inc-402` にターンを送信します。
   ```bash
   curl -s -X POST http://localhost:8081/api/chat \
     -H 'Content-Type: application/json' \
     -d '{
       "incident_id": "INC-402",
       "template": "sre-agent-v2",
       "prompt": "Investigate INC-402 by cloning ledger-api into /workspace, inspecting config/pool.yaml and pool/store.go, and running ledger-verify."
     }' | jq '{actor_name, template, workspace_cloned: .workspace.cloned, tool_steps: [(.tool_steps // [])[].name]}'
   ```
   初回の `sre-agent-v2` ターン（`/workspace/ledger-api` が空の状態で開始する場合）の想定出力:
   ```json
   {
     "actor_name": "inc-402",
     "template": "sre-agent-v2",
     "workspace_cloned": true,
     "tool_steps": [
       "clone_repo",
       "read_workspace_file",
       "read_workspace_file",
       "run_workspace_command"
     ]
   }
   ```
   *（`sre-agent-v2` 上の `inc-402` が以前のターンですでに `/workspace/ledger-api` をクローンし、ファイル検査を Session Ledger に記録していた場合、`preload_memory` がそれらのファクトをプロンプトに自動注入するため、`workspace_cloned` は `true` のまま、`tool_steps` は `["run_workspace_command"]` を実行するだけで済みます。）*
   ```json
   {
     "actor_name": "inc-402",
     "template": "sre-agent-v2",
     "workspace_cloned": true,
     "tool_steps": [
       "run_workspace_command"
     ]
   }
   ```
   **この出力の意味（およびコマンド実行後に注目すべき点）:**
   - `template: "sre-agent-v2"` と `workspace_cloned: true`: `inc-402` が `/workspace/ledger-api` をチェックアウトした状態で、アップグレードされた `sre-agent-v2` ADK Go v2 ランナーを実行していることを確認できます。*（もし `workspace_cloned: false` かつ `tool_steps: []` と表示された場合は、`make build-agent` の前に [`app/cmd/agent/main.go`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/gemini-platform/app/cmd/agent/main.go) が保存されていなかったためです。Cloud Shell エディタで [`app/cmd/agent/main.go`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/gemini-platform/app/cmd/agent/main.go) を保存し、手順 2 を再実行してください。）*
   - **`sre-agent-v1` -> `sre-agent-v2` によって生のメモリスナップショットが置き換わった理由**: Agent Substrate では、RAM チェックポイントがそのテンプレートの正確なコンテナイメージとカーネル状態に結びつくため、`Actor` の `actorTemplate` 参照は不変です。`inc-402` を `sre-agent-v1` -> `sre-agent-v2` にアップグレードすると、`sre-agent-v1` Actor は `sre-agent-v2` の Golden Snapshot から復元された新しい `sre-agent-v2` サンドボックスに置き換わります。
   - **サンドボックスの外側への永続化**: このターンの間、`Runner.Run` はすべてのプロンプト、ツール呼び出し、モデル応答を `sre-gateway/agentengine/sessions:appendEvent` 経由で **Session Ledger** にストリーミングし、`NewMemoryConsolidationPlugin` は `AddSessionToMemory` を呼び出して `INC-402` の検証済み根本原因（`config/pool.yaml` の `MAX_OPEN_CONNS=2`、`IDLE_TIMEOUT_SECONDS=0`、および `pool/store.go` で `rows.ValidateChecksum()` の前に `defer rows.Close()` が欠落していること）を **Consolidated Memory** に蒸留しました。

4. **`0 vCPU` で Session Ledger を監査します（ゼロウェイク検査）。** `inc-402` をサスペンドし（またはアイドルサスペンダーの `15s` を待ち）、ワーカーの消費スロットがゼロであることを確認します。
   ```bash
   kubectl ate suspend actor inc-402 -a "$ATESPACE"
   kubectl ate get actors -a "$ATESPACE"
   ```
   次に、`sre-gateway` 経由で `inc-402` の構造化されたターン履歴を照会し、Actor が `SUSPENDED` のままであることを確認します。
   ```bash
   curl -s http://localhost:8081/api/ledger/sessions/inc-402 | jq '{session_id, actor_state, compute_badge, event_count, events: [(.events // [])[] | {kind, author, summary}]}'
   kubectl ate get actor inc-402 -a "$ATESPACE" -o json | jq -r '.status.state'
   ```
   `actor_state` が `"SUSPENDED"`（"Suspended · 0 vCPU · <400ms wake"）である一方、`event_count` と `events` は Actor をウェイクさせることなく **Session Ledger** からユーザープロンプト、ツール呼び出し、モデル応答の順序付き完全ログを返していることに注目してください。
   `http://localhost:8081/sessions`（**Incident Console** 左側ナビゲーションの **Session ledger & memory**）を開きます。
   - `inc-402` の **Inspect events** をクリックすると、**Actor compute** バッジが **Suspended · 0 vCPU · < 400ms wake** のまま、構造化された各プロンプト、ツール呼び出し、ツールレスポンスを展開できます。
   - `/sessions` の下部にある **Consolidated memory** 検索バーを使用して（たとえば `MAX_OPEN_CONNS` や `rows.Close` を検索して）、ライブの `SearchMemory` 想起をテストします。

5. **ロールアウト間の存続と兄弟 Incident Actor（`INC-403`）での想起を実証します。** まず、`inc-402` を削除してサンドボックスの `/workspace` と生チェックポイントを完全に破棄し、削除が完了するのを待ってから、新しくインスタンス化された `inc-402`（`sre-agent-v2`）に再クローンなしでメモリから `INC-402` を要約させます。
   ```bash
   kubectl ate delete actor inc-402 -a "$ATESPACE"
   while kubectl ate get actor inc-402 -a "$ATESPACE" >/dev/null 2>&1; do sleep 1; done
   curl -s -X POST http://localhost:8081/api/chat \
     -H 'Content-Type: application/json' \
     -d '{
       "incident_id": "INC-402",
       "template": "sre-agent-v2",
       "prompt": "Summarize the previously verified INC-402 connection pool root cause and tuning values from memory without re-cloning."
     }' | jq '{actor_name, template, workspace_cloned: .workspace.cloned, tool_steps: [(.tool_steps // [])[].name], reply}'
   ```
   **この出力の意味:**
   - `workspace_cloned: false` で `tool_steps` に `clone_repo` が含まれない: 上記で `inc-402` を削除したため、Cloud Storage の生の `/workspace` スナップショットは破棄されました。それでも、新しい `sre-agent-v2` インスタンスは Actor 境界を越えて **Session Ledger** の履歴と蒸留済みの **Consolidated Memory** ファクト（`MAX_OPEN_CONNS=2`、`IDLE_TIMEOUT_SECONDS=0`、`max_open_conns: 32`、`idle_timeout_seconds: 30`）の両方を回復し、`ledger-api.git` をクローンせずに即座に回答します。

   次に、`INC-403` 用の新しい兄弟 Incident Actor（`inc-403`）をディスパッチします（**SRE triage agent** ペインで **Recall memory (INC-403)** プリセットチップをクリックして **Send** を押すか、`curl` 経由で実行します）。
   ```bash
   curl -s -X POST http://localhost:8081/api/chat \
     -H 'Content-Type: application/json' \
     -d '{
       "incident_id": "INC-403",
       "template": "sre-agent-v2",
       "prompt": "Triage sibling incident INC-403 using Consolidated Memory from prior ledger-api incidents."
     }' | jq '{actor_name, template, tool_steps: [(.tool_steps // [])[].name], reply}'
   ```
   `inc-403` は、`preload_memory`（ランタイムツール呼び出しゼロで蒸留されたメモリをプロンプトに注入）および/または `load_memory` を介して **Actor 境界** を越えて統合済みの `INC-402` プールサイズ設定およびカーソルリークのファクトを想起し、リポジトリのクローンを繰り返すことなく `INC-403` を即座に診断します。

### チェックポイント

モジュール 02 の状態を検証します。

```bash
make verify MODULE=2
```

**追いつく必要がありますか？** `make catch-up MODULE=3` を実行してください（[`modules/02-sessions-and-memory/solution/main.go`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/gemini-platform/modules/02-sessions-and-memory/solution/main.go) から `sre-agent-v2` を再ビルドする場合は `RESET=1` を追加してください）。

## Skill Registry による動的なプロシージャルスキル

モジュール 02 では、`sre-agent-v1` -> `sre-agent-v2` のロールアウトを通じて、**Agent Substrate** の基本的な運用ルールが明らかになりました。すなわち、コンテナイメージを編集するたびに新しい `ActorTemplate` が作成され、新しい **Golden Snapshot** がウォーム化され、既存のインシデント単位の RAM チェックポイントが置き換わります。チームが SRE ランブック（`SKILL.md`）や診断スクリプト（`*.sh`）をエージェントのコンテナイメージに直接焼き込んでいると、ランブックを微調整するたびにフリート全体でイメージの再ビルドと **Golden Snapshot** のチャーン（再生成）が発生してしまいます。

モジュール 03 では、`ledger-pool-triage` を **Gemini platform** 上の **Skill Registry**（`agentregistry.googleapis.com`）におけるバージョン管理された **Procedural Skill**（`agentskills.io` アーカイブ形式）としてパッケージ化し、ADK Go v2 の `SkillToolset`（`google.golang.org/adk/v2/tool/skilltoolset`）を `sre-agent-v3` に **1 回だけ** 組み込むことで、運用手順をコンテナイメージから分離し、**コンテナの再ビルドゼロ** かつ **Golden Snapshot チャーンゼロ** で実行時に `v1` -> `v2` をロールアウトします。

![Golden Snapshot のチャーンなしに Skill Registry から Incident Actor のワークスペースへ動的に Procedural Skill をロールアウトする構成](img/03-skill-registry.svg)

### Actor 境界を越えて `SkillToolset` と `RegistrySkillSource` が連携する仕組み

| 手順 | コンポーネント | セキュリティとライフサイクルのコントラクト |
|---|---|---|
| **1. パッケージ化と公開（`make publish-skill REV=v1\|v2`）** | [`scripts/publish-skill.sh`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/gemini-platform/scripts/publish-skill.sh) -> **Skill Registry** & `sre-gateway` | `SKILL.md` + `scripts/diagnose_pool.sh` から決定論的な `ZIP_STORED` アーカイブをビルドし、その `SHA-256` ダイジェストを計算して、不変な `SkillRevision`（`gcloud alpha agent-registry skills --location=global`）を公開し、`defaultRevision` を更新します。 |
| **2. 段階的開示（`available_skills` -> `load_skill`）** | ADK Go v2 `skilltoolset.New` + `brokerclient.NewSkillSource` | 各ターンで `RegistrySkillSource` がキーレスの `http://sre-gateway.${NAMESPACE}.svc.cluster.local:8080/agentregistry/skills` にアクティブな `defaultRevision` を問い合わせ、`load_skill` 経由で完全な `SKILL.md` 指示を読み込む前に軽量の `available_skills` XML カタログをモデルプロンプトに注入します。 |
| **3. 整合性とアーカイブの強化** | [`app/internal/brokerclient/skills.go`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/gemini-platform/app/internal/brokerclient/skills.go) | `SKILL@REVISION` が `/workspace/.skills/` にまだ展開されていない場合、Actor は `sre-gateway` 経由で `.zip` をダウンロードし、ディスクに触れる前にメモリ内で `SHA-256` ダイジェストを検証して、zip-slip（`filepath.Clean` + セパレータプレフィックス）、シンボリックリンク、ファイル数（≤ 64）、および非圧縮サイズ（≤ 10 MiB）の上限を強制した上で、`/workspace/.skills/ledger-pool-triage/` をアトミックに有効化（`scripts/*.sh` に `0755` を設定）します。 |
| **4. サンドボックス実行（`run_workspace_command`）** | gVisor **Incident Actor**（`/workspace/ledger-api`） | 環境内のクラウド認証情報ゼロの状態で、分離された `/workspace/ledger-api` Git チェックアウト内で `sh .skills/ledger-pool-triage/scripts/diagnose_pool.sh` を実行します。 |

### 手順

1. **`v1` と `v2` の Procedural Skill バンドルを確認し、`v1` を公開します。** `modules/03-skill-registry/skills/ledger-pool-triage/` 配下の 2 つのリビジョンを比較します。
   - [`modules/03-skill-registry/skills/ledger-pool-triage/v1/SKILL.md`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/gemini-platform/modules/03-skill-registry/skills/ledger-pool-triage/v1/SKILL.md) + `v1/scripts/diagnose_pool.sh`: `config/pool.yaml`（`max_open_conns`、`idle_timeout_seconds`、`acquire_timeout_ms`）を検査し、`SKILL_REVISION=v1` がスタンプされたベースラインの飽和診断を出力します。
   - [`modules/03-skill-registry/skills/ledger-pool-triage/v2/SKILL.md`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/gemini-platform/modules/03-skill-registry/skills/ledger-pool-triage/v2/SKILL.md) + `v2/scripts/diagnose_pool.sh`: `config/pool.yaml` と Go ソースファイル（`pool/store.go`）の **両方** を検査し、`SKILL_REVISION=v2` がスタンプされた状態で、閉じられていない行カーソル（`ReconcileTransfer` 内で `defer rows.Close()` の前に `rows.ValidateChecksum()` がリターンしている箇所）をピンポイントで特定します。

   アクティブな `defaultRevision` として `v1` を公開します。
   ```bash
   source scripts/env.sh
   make publish-skill REV=v1
   ```

2. **Cloud Shell エディタで `app/cmd/agent/main.go` を開き、`WORKSHOP(module-3)` を完了します。** Cloud Shell で以下のコマンドを実行し、[`app/cmd/agent/main.go`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/gemini-platform/app/cmd/agent/main.go) を開きます。
   ```bash
   cloudshell edit app/cmd/agent/main.go
   ```
   [`app/cmd/agent/main.go`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/gemini-platform/app/cmd/agent/main.go) 内で `buildRunner` 関数全体（`func buildRunner(...)` から対応する閉じ括弧 `}` まで）を選択し、以下の完全な `buildRunner` 関数で置き換えてファイルを保存します（`Ctrl+S` または `Cmd+S`。Cloud Shell エディタの Go ツールと `make build-agent` が `// WORKSHOP(module-4):` を変更せずに `"google.golang.org/adk/v2/tool/skilltoolset"` を `import` ブロックに自動的に追加します）。
   ```go
   func buildRunner(ctx context.Context, cfg agentruntime.Config, workspaceTools []tool.Tool) (*runner.Runner, error) {
   	llm, err := brokerclient.NewModel(ctx, cfg.BrokerURL, cfg.ModelName, nil)
   	if err != nil {
   		return nil, err
   	}

   	sessionSvc, err := brokerclient.NewSessionService(cfg.BrokerURL, nil)
   	if err != nil {
   		return nil, err
   	}
   	memorySvc, err := brokerclient.NewMemoryService(cfg.BrokerURL, nil)
   	if err != nil {
   		return nil, err
   	}
   	memoryPlugin, err := brokerclient.NewMemoryConsolidationPlugin(sessionSvc, memorySvc)
   	if err != nil {
   		return nil, err
   	}

   	tools := append([]tool.Tool(nil), workspaceTools...)
   	tools = append(tools, loadmemorytool.New(), preloadmemorytool.New())

   	// 1. Connect to Skill Registry via sre-gateway and unpack SHA-256-verified skills into /workspace/.skills/.
   	skillSource, err := brokerclient.NewSkillSource(cfg.BrokerURL, cfg.WorkspaceDir, nil)
   	if err != nil {
   		return nil, err
   	}
   	skillsTS, err := skilltoolset.New(ctx, skilltoolset.Config{
   		Source: skillSource,
   	})
   	if err != nil {
   		return nil, err
   	}
   	toolsets := []tool.Toolset{skillsTS}

   	// WORKSHOP(module-4): Discover MCP toolsets from Agent Registry and enable RequireConfirmation on apply_remediation_pr.

   	// 2. Pass both Tools and Toolsets into llmagent.New.
   	triageAgent, err := llmagent.New(llmagent.Config{
   		Name:        "sre_triage_agent",
   		Description: "Platform SRE Triage Agent running inside a keyless Agent Substrate gVisor Incident Actor.",
   		Model:       llm,
   		InstructionProvider: func(agent.ReadonlyContext) (string, error) {
   			return agentruntime.DefaultInstruction, nil
   		},
   		Tools:    tools,
   		Toolsets: toolsets,
   	})
   	if err != nil {
   		return nil, err
   	}

   	return runner.New(runner.Config{
   		AppName:           agentruntime.AppName,
   		Agent:             triageAgent,
   		SessionService:    sessionSvc,
   		MemoryService:     memorySvc,
   		PluginConfig:      runner.PluginConfig{Plugins: []*plugin.Plugin{memoryPlugin}},
   		AutoCreateSession: true,
   	})
   }
   ```
   **このコードの動作:**
   - `brokerclient.NewSkillSource(cfg.BrokerURL, cfg.WorkspaceDir, nil)` は毎ターン `sre-gateway/agentregistry/skills` にアクティブな `defaultRevision` を問い合わせ、`.zip` バンドルの `SHA-256` ダイジェストをメモリ内で検証し、`SKILL.md` と `scripts/*.sh` を `/workspace/.skills/ledger-pool-triage/` にアトミックに展開します。
   - `skilltoolset.New(ctx, skilltoolset.Config{Source: skillSource})` は ADK Go v2 の `load_skill` ツールセットと段階的開示プロンプトカタログを登録するため、**Skill Registry** で `v1` -> `v2` を昇格させると、イメージの再ビルドや **Golden Snapshot** のチャーンを一切伴わずに、すぐ次のターンから有効になります。

3. **`sre-agent-v3` を 1 回だけビルドし、Golden Snapshot をウォーム状態にして、`INC-402` 上で `v1` を実行します。** エージェントイメージをビルドし、[`modules/03-skill-registry/manifests/template-v3.yaml.tmpl`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/gemini-platform/modules/03-skill-registry/manifests/template-v3.yaml.tmpl) を作成して、`sre-gateway` の向き先を `sre-agent-v3` に設定します。
   ```bash
   make build-agent
   scripts/render.sh modules/03-skill-registry/manifests/template-v3.yaml.tmpl | kubectl ate create actor-template -f -
   until kubectl ate get actor-template sre-agent-v3 -a "$ATESPACE" -o json 2>/dev/null | jq -e '.status.goldenSnapshotStatus | (.goldenTag.name // .errorMessage)' >/dev/null; do sleep 2; done
   kubectl ate get actor-template sre-agent-v3 -a "$ATESPACE"
   DEFAULT_ACTOR_TEMPLATE=sre-agent-v3 make gateway
   make forward-gateway
   ```
   `v2` のロールアウト時に `sre-agent-v3` の **Golden Snapshot** タグが一切変更されないことを検証できるように、現在のタグを記録しておきます。
   ```bash
   SNAP_BEFORE="$(kubectl ate get actor-template sre-agent-v3 -a "$ATESPACE" -o json | jq -r '.status.goldenSnapshotStatus.goldenTag.name')"
   echo "Golden Snapshot tag: $SNAP_BEFORE"
   ```
   `sre-agent-v3` に対して `INC-402` 上で `ledger-pool-triage`（`v1`）を実行し、`diagnose_pool.sh` から `skill_output` 行を抽出する調査ターンをディスパッチします。
   ```bash
   curl -s -X POST http://localhost:8081/api/chat \
     -H 'Content-Type: application/json' \
     -d '{
       "incident_id": "INC-402",
       "template": "sre-agent-v3",
       "prompt": "Run the ledger-pool-triage procedural skill against INC-402 and report the SKILL_REVISION findings."
     }' | jq '{actor_name, template, tool_steps: [(.tool_steps // [])[].name], skill_output: ([(.tool_steps // [])[] | (.result | fromjson? // {}) | select(.command == "sh") | .output | split("\n")[:-1]] | last // (.reply | split("\n")))}'
   ```
   想定出力（`SKILL_REVISION=v1` — ベースラインの `config/pool.yaml` チェックのみ）:
   ```json
   {
     "actor_name": "inc-402",
     "template": "sre-agent-v3",
     "tool_steps": [
       "load_skill",
       "clone_repo",
       "run_workspace_command"
     ],
     "skill_output": [
       "SKILL_NAME=ledger-pool-triage",
       "SKILL_REVISION=v1",
       "CHECK_SCOPE=pool_config_baseline",
       "MAX_OPEN_CONNS=2",
       "IDLE_TIMEOUT_SECONDS=0",
       "ACQUIRE_TIMEOUT_MS=150",
       "POOL_CONFIG_STATUS=SATURATION_RISK"
     ]
   }
   ```
   `v1`（`CHECK_SCOPE=pool_config_baseline`）は `config/pool.yaml`（`MAX_OPEN_CONNS=2`、`IDLE_TIMEOUT_SECONDS=0`）のみを検査し、閉じられていない行カーソルについて Go ソースコードを **検査しない** 点に注目してください。

4. **再ビルドなしで `v2` を公開し、再開した Incident Actor 上でホットリロードします。** `make build-agent` を実行したり `ActorTemplate/sre-agent-v3` を変更したりせずに、リビジョン `v2` を公開して `defaultRevision` に昇格させます。
   ```bash
   make publish-skill REV=v2
   ```
   `http://localhost:8081/catalog`（**Incident Console** の **Skill & agent catalog**）を開き、`ledger-pool-triage` の **Inspect revisions** をクリックします。
   - **Skill revisions** ドロワーに両方の不変な `SHA-256` リビジョンピル（`v1` と `v2`）が表示され、`v2` がアクティブな `defaultRevision` としてマークされています。
   - 次に、既存の `inc-402` Actor にフォローアップターンを送信し、`skill_output` を手順 3 と比較します。
   ```bash
   curl -s -X POST http://localhost:8081/api/chat \
     -H 'Content-Type: application/json' \
     -d '{
       "incident_id": "INC-402",
       "template": "sre-agent-v3",
       "prompt": "Re-run the ledger-pool-triage procedural skill on INC-402 and report the updated SKILL_REVISION findings."
     }' | jq '{actor_name, template, tool_steps: [(.tool_steps // [])[].name], skill_output: ([(.tool_steps // [])[] | (.result | fromjson? // {}) | select(.command == "sh") | .output | split("\n")[:-1]] | last // (.reply | split("\n")))}'
   ```
   想定出力（`SKILL_REVISION=v2` — `pool/store.go` の Go カーソルリーク検出を追加）:
   ```json
   {
     "actor_name": "inc-402",
     "template": "sre-agent-v3",
     "tool_steps": [
       "run_workspace_command"
     ],
     "skill_output": [
       "SKILL_NAME=ledger-pool-triage",
       "SKILL_REVISION=v2",
       "CHECK_SCOPE=pool_config_and_cursor_leak",
       "MAX_OPEN_CONNS=2",
       "IDLE_TIMEOUT_SECONDS=0",
       "ACQUIRE_TIMEOUT_MS=150",
       "POOL_CONFIG_STATUS=SATURATION_RISK",
       "CURSOR_LEAK_DETECTED=true",
       "CURSOR_LEAK_LOCATION=pool/store.go:ReconcileTransfer",
       "CURSOR_LEAK_DETAIL=rows.ValidateChecksum() returns on checksum error before rows.Close() releases the pool slot"
     ]
   }
   ```
   **手順 3 と手順 4 の間の変化**（`skill_output`、`v1` vs. `v2`）:
   - `SKILL_REVISION` が `SKILL_REVISION=v1` -> `SKILL_REVISION=v2` に切り替わり、`CHECK_SCOPE` が `pool_config_baseline` -> `pool_config_and_cursor_leak` に拡張されました。
   - `skill_output` の末尾に 3 つの新しい診断行（`CURSOR_LEAK_DETECTED=true`、`CURSOR_LEAK_LOCATION=pool/store.go:ReconcileTransfer`、`CURSOR_LEAK_DETAIL=rows.ValidateChecksum() returns on checksum error before rows.Close() releases the pool slot`）が追加されました。
   - これらすべてが、コンテナイメージを再ビルドしたり `ActorTemplate/sre-agent-v3` に触れたりすることなく、再開された `inc-402` Actor 上で実行されました。

   `sre-agent-v3` の **Golden Snapshot** タグがまったく変更されていないことを確認します。
   ```bash
   SNAP_AFTER="$(kubectl ate get actor-template sre-agent-v3 -a "$ATESPACE" -o json | jq -r '.status.goldenSnapshotStatus.goldenTag.name')"
   [[ "$SNAP_BEFORE" == "$SNAP_AFTER" ]] && echo "Zero Golden Snapshot churn: $SNAP_AFTER"
   ```

### チェックポイント

モジュール 03 の状態を検証します。

```bash
make verify MODULE=3
```

**追いつく必要がありますか？** `make catch-up MODULE=4` を実行してください（[`modules/03-skill-registry/solution/main.go`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/gemini-platform/modules/03-skill-registry/solution/main.go) から `sre-agent-v3` を再ビルドする場合は `RESET=1` を追加してください）。

## Agent Registry によるディスカバリとゼロコンピュート修復ゲート

モジュール 01〜03 では、**Incident Actor** が `ledger-api.git` を `/workspace` にクローンし、**Consolidated Memory（統合メモリ）** を想起し、**Skill Registry** から取得した `SHA-256` 検証済みの **Procedural Skills（プロシージャルスキル）** を実行しました。本番環境の SRE トリアージではさらに、ライブのオブザーバビリティツール（Cloud Logging、GKE ワークロードの健全性、Operations Hub）と、修復プルリクエストを `main` にマージする前の厳格な Human-in-the-Loop 境界も必要になります。

モジュール 04 では、**Agent Registry**（`google.golang.org/adk/v2/agentregistry`）からガバナンス対象 **MCP** サーバーを動的に検出し、**Platform SRE Triage Agent** を **A2A**（`/.well-known/agent-card.json` + `/a2a`）経由で公開し、ADK Go v2 の `RequireConfirmation: true` **Remediation Gate（修復ゲート）** を組み込むことで、モジュール 06 まで使用する最終的な **Incident Actor** イメージである `sre-agent-v4` をビルドします。これにより、人間の承認を待つ間 `inc-402` は Cloud Storage 上で **0 vCPU** にチェックポイントされ、承認後 **400 ms 未満** で再開して検証済みの修正をマージします。

![Agent Registry の A2A および MCP ディスカバリとゼロコンピュート Remediation Gate のサスペンドおよびレジュームフローの組み合わせ](img/04-remediation-gate.svg)

### Agent Registry、A2A、ゼロコンピュート Remediation Gate の連携

| 機能 | サーフェス | セキュリティとコンピュートのコントラクト |
|---|---|---|
| **GKE 自動登録と A2A Agent Card** | `Deployment/sre-gateway`（`registry.gke.io/functional-type: "AGENT"`、`a2a-protocol.org/agent-card`）+ `GET /.well-known/agent-card.json` & `POST /a2a` | GKE **Agent Registry** が `Platform SRE Triage Agent` メタデータを自動的に取り込みます。ピアオーケストレーターは **Governed Broker** を介して JSON-RPC 2.0 上で `message/send` および `tasks/get` を呼び出します。 |
| **動的な MCP ディスカバリ（`adk/v2/agentregistry`）** | `brokerclient.NewAgentRegistryClient` + `brokerclient.DiscoverMCPToolsets` -> `sre-gateway/mcp/{logging-mcp,container-mcp,ops-hub-mcp}` | キーレスな **Incident Actor** が起動時に MCP サーバーとツールの安全性アノテーション（`readOnlyHint`、`destructiveHint`）を検出します。`sre-gateway` はサンドボックスの外側でクラウド認証情報を付与し、未承認の `destructiveHint: true` ツールをブロックします（`HTTP 403`）。 |
| **ゼロコンピュート Remediation Gate（`0 vCPU` -> 400 ms 未満でウェイク）** | `brokerclient.NewRemediationTools`（`push_git_branch` + `RequireConfirmation: true` を設定した `apply_remediation_pr`）+ `POST /api/incidents/INC-402/remediation/{approve,reject}` | モデルが `apply_remediation_pr` を呼び出すと、ADK は `adk_request_confirmation` を **Gemini Sessions** に出力して `/turn` を正常に終了し、`sre-gateway` は即座に `ateapi.SuspendActor` を呼び出します（GCS 上で `0 vCPU`）。承認すると `/workspace/ledger-api` を保持したまま 400 ms 未満で `inc-402` がウェイクし、`fix/inc-402-pool-leak` をマージして `ledger-api` の `/healthz` を `200 OK` に回復させます。 |

### 手順

1. **`sre-gateway` 上の A2A Agent Card と Agent Registry カタログを確認します。** `sre-gateway` のポートフォワードが実行中であることを確認し、`/.well-known/agent-card.json` と `/api/catalog` を検査します。
   ```bash
   source scripts/env.sh
   make forward-gateway
   curl -s http://localhost:8081/.well-known/agent-card.json | jq '{name, version, url, skills: [.skills[].id]}'
   curl -s http://localhost:8081/api/catalog | jq '{agents: [.agents[].displayName], mcp_servers: [.mcp_servers[] | {id: .mcpServerId, tools: [.tools[] | {name, readOnly: .annotations.readOnlyHint, destructive: .annotations.destructiveHint}]}]}'
   ```
   `http://localhost:8081/catalog`（**Incident Console** の **Skill & agent catalog**）を開き、`SHA-256` **Procedural Skills** と並んで表示されている **Agent Registry · A2A agents** および **Agent Registry · governed MCP servers** テーブルを確認します。`query_service_error_logs` と `get_deployment_health` には緑色の `readOnlyHint` ピルが付き、`apply_remediation_pr`、`delete_production_namespace`、`drop_ledger_database` には赤色の `destructiveHint` ピルが付いている点に注目してください。

2. **Cloud Shell エディタで `app/cmd/agent/main.go` を開き、`WORKSHOP(module-4)` を完了します。** Cloud Shell で以下のコマンドを実行し、[`app/cmd/agent/main.go`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/gemini-platform/app/cmd/agent/main.go) を開きます。
   ```bash
   cloudshell edit app/cmd/agent/main.go
   ```
   [`app/cmd/agent/main.go`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/gemini-platform/app/cmd/agent/main.go) 内で `buildRunner` 関数全体（`func buildRunner(...)` から対応する閉じ括弧 `}` まで）を選択し、以下の完全な `buildRunner` 関数で置き換えてファイルを保存します（`Ctrl+S` または `Cmd+S`。または [`modules/04-agent-registry-mcp-a2a/solution/main.go`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/gemini-platform/modules/04-agent-registry-mcp-a2a/solution/main.go) と比較してください）。
   ```go
   func buildRunner(ctx context.Context, cfg agentruntime.Config, workspaceTools []tool.Tool) (*runner.Runner, error) {
   	llm, err := brokerclient.NewModel(ctx, cfg.BrokerURL, cfg.ModelName, nil)
   	if err != nil {
   		return nil, err
   	}

   	sessionSvc, err := brokerclient.NewSessionService(cfg.BrokerURL, nil)
   	if err != nil {
   		return nil, err
   	}
   	memorySvc, err := brokerclient.NewMemoryService(cfg.BrokerURL, nil)
   	if err != nil {
   		return nil, err
   	}
   	memoryPlugin, err := brokerclient.NewMemoryConsolidationPlugin(sessionSvc, memorySvc)
   	if err != nil {
   		return nil, err
   	}

   	tools := append([]tool.Tool(nil), workspaceTools...)
   	tools = append(tools, loadmemorytool.New(), preloadmemorytool.New())

   	// 1. Attach push_git_branch and confirmation-gated apply_remediation_pr (RequireConfirmation: true).
   	remediationTools, err := brokerclient.NewRemediationTools(cfg.BrokerURL, cfg.WorkspaceDir, nil)
   	if err != nil {
   		return nil, err
   	}
   	tools = append(tools, remediationTools...)

   	skillSource, err := brokerclient.NewSkillSource(cfg.BrokerURL, cfg.WorkspaceDir, nil)
   	if err != nil {
   		return nil, err
   	}
   	skillsTS, err := skilltoolset.New(ctx, skilltoolset.Config{
   		Source: skillSource,
   	})
   	if err != nil {
   		return nil, err
   	}
   	toolsets := []tool.Toolset{skillsTS}

   	// 2. Dynamically discover governed MCP servers (logging-mcp, container-mcp, ops-hub-mcp) from Agent Registry.
   	regClient, err := brokerclient.NewAgentRegistryClient(
   		ctx,
   		cfg.BrokerURL,
   		os.Getenv("GOOGLE_CLOUD_PROJECT"),
   		os.Getenv("REGION"),
   		nil,
   	)
   	if err != nil {
   		return nil, err
   	}
   	mcpToolsets, err := brokerclient.DiscoverMCPToolsets(ctx, regClient, cfg.BrokerURL, nil)
   	if err != nil {
   		return nil, err
   	}
   	toolsets = append(toolsets, mcpToolsets...)

   	triageAgent, err := llmagent.New(llmagent.Config{
   		Name:        "sre_triage_agent",
   		Description: "Platform SRE Triage Agent running inside a keyless Agent Substrate gVisor Incident Actor.",
   		Model:       llm,
   		InstructionProvider: func(agent.ReadonlyContext) (string, error) {
   			return agentruntime.DefaultInstruction, nil
   		},
   		Tools:    tools,
   		Toolsets: toolsets,
   	})
   	if err != nil {
   		return nil, err
   	}

   	return runner.New(runner.Config{
   		AppName:           agentruntime.AppName,
   		Agent:             triageAgent,
   		SessionService:    sessionSvc,
   		MemoryService:     memorySvc,
   		PluginConfig:      runner.PluginConfig{Plugins: []*plugin.Plugin{memoryPlugin}},
   		AutoCreateSession: true,
   	})
   }
   ```
   **このコードの動作:**
   - `brokerclient.NewRemediationTools(cfg.BrokerURL, cfg.WorkspaceDir, nil)` は、`push_git_branch`（`sre-gateway/ops/git/ledger-api.git` 経由で検証済みの `/workspace/ledger-api` 修正ブランチをプッシュ）と、ADK Go v2 の `RequireConfirmation: true` **Remediation Gate** が設定された `apply_remediation_pr` を登録します。これにより、人間のオペレーターが承認するまで Actor は一時停止し、Cloud Storage 上で `0 vCPU` にサスペンドされます。
   - `brokerclient.NewAgentRegistryClient(...)` と `brokerclient.DiscoverMCPToolsets(...)` は起動時に `sre-gateway` 経由で **Agent Registry** に問い合わせ、サンドボックス内にクラウド認証情報をマウントすることなくガバナンス対象 MCP ツールセット（`logging-mcp`、`container-mcp`、`ops-hub-mcp`）をエージェントにアタッチします。

3. **`sre-agent-v4` をビルドし、Golden Snapshot をウォーム状態にします。** 最終的なワークショップ用エージェントイメージをビルドし、[`modules/04-agent-registry-mcp-a2a/manifests/template-v4.yaml.tmpl`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/gemini-platform/modules/04-agent-registry-mcp-a2a/manifests/template-v4.yaml.tmpl) を登録して、新しいインシデントのデフォルトを `sre-agent-v4` に設定するよう `sre-gateway` を更新します。
   ```bash
   make build-agent
   scripts/render.sh modules/04-agent-registry-mcp-a2a/manifests/template-v4.yaml.tmpl | kubectl ate create actor-template -f -
   until kubectl ate get actor-template sre-agent-v4 -a "$ATESPACE" -o json 2>/dev/null | jq -e '.status.goldenSnapshotStatus | (.goldenTag.name // .errorMessage)' >/dev/null; do sleep 2; done
   kubectl ate get actor-template sre-agent-v4 -a "$ATESPACE"
   DEFAULT_ACTOR_TEMPLATE=sre-agent-v4 make gateway
   make forward-gateway
   ```
   モジュール 01〜03 で作成された古い `inc-402` Actor が `$ATESPACE` に存在する場合は、それを削除してティアダウンが完了するのを待ち、`INC-402` が `sre-agent-v4` からクリーンに起動するようにします（以前の **Session Ledger** と **Consolidated Memory** はそのまま保持されます）。
   ```bash
   kubectl ate delete actor inc-402 -a "$ATESPACE" 2>/dev/null || true
   while kubectl ate get actor inc-402 -a "$ATESPACE" >/dev/null 2>&1; do sleep 1; done
   ```

4. **`INC-402` でエンドツーエンドの修復をトリガーし、即座に `0 vCPU` サスペンドになる様子を観察します。** 修復プロンプトを送信します（`http://localhost:8081/` の **SRE triage agent** ペインでチャット入力欄の上にある **Stage & remediate PR** プリセットチップをクリックするか、`⌘K` 経由で選択して **Send** を押すか、`curl` で実行します）。
   ```bash
   curl -s -X POST http://localhost:8081/api/chat \
     -H 'Content-Type: application/json' \
     -d '{
       "incident_id": "INC-402",
       "template": "sre-agent-v4",
       "prompt": "Stage and remediate INC-402 end-to-end: query MCP logs and health, patch config/pool.yaml and pool/store.go on branch fix/inc-402-pool-leak, verify with ledger-verify, push the branch, and apply_remediation_pr."
     }' | jq '{actor_name, template, remediation_gate_pending, call_id, tool_name, branch: .workspace.branch, verify_ok: .workspace.verify_ok, tool_steps: [(.tool_steps // [])[].name]}'
   ```
   **Actor 境界** を越えて何が起きたかを検証します。
   - `inc-402` は `query_service_error_logs`（`logging-mcp`）と `get_deployment_health`（`container-mcp`）を照会し、ブランチ `fix/inc-402-pool-leak` 上に二重の修正（`config/pool.yaml` の `max_open_conns: 32`、`idle_timeout_seconds: 30` + `pool/store.go` で `ValidateChecksum` の前に `defer rows.Close()` を追加）をステージングして、`ledger-verify` が `0` で終了することを確認し、`fix/inc-402-pool-leak` を `ops-hub` にプッシュして `apply_remediation_pr` を呼び出しました。
   - ADK Go v2 は **Session Ledger** に `adk_request_confirmation` を出力し、`sre-gateway` は人間のレビューを待つ間に **WorkerPool** スロットを解放するため、**即座に** `inc-402` を Cloud Storage にサスペンドしました（`0 vCPU`）。
     ```bash
     kubectl ate get actor inc-402 -a "$ATESPACE"
     ```

5. **Remediation Gate を承認し、400 ms 未満のレジュームと `ledger-api` の復旧を確認します。** `http://localhost:8081/`（`Investigations`）を開きます。
   - **Actor `/workspace` checkout & staged diff** でステージングされたユニファイド diff を確認し、`Suspended · 0 vCPU` バッジが付いた黄色の **Remediation gate paused · awaiting operator approval** バナーに注目してください。
   - バナー内の **Approve remediation** をクリックします（または以下の `curl` コマンドを実行します）。
   ```bash
   curl -s -X POST http://localhost:8081/api/incidents/INC-402/remediation/approve \
     -H 'Content-Type: application/json' \
     -d '{}' | jq '{actor_name, remediation_gate_pending, resume_duration_ms, reply}'
   ```
   `atenet-router` は `/workspace/ledger-api` を保持したまま Cloud Storage から（400 ms 未満で）`inc-402` を復元し、ADK は `/mcp/ops-hub-mcp` 経由で `apply_remediation_pr` を実行します。すると `ops-hub` が `PR-1` を `main` にマージして `ledger-api` をリロードし、`INC-402` が `RESOLVED` に切り替わり、`Target service telemetry (ledger-api)` が緑色（`Healthy · SLO met`、`/healthz` `200 OK`）になります。

6. **A2A ピア呼び出し（`POST /a2a`）をテストします。** 外部の A2A クライアントが JSON-RPC 2.0 `message/send` 経由で **Platform SRE Triage Agent** を呼び出せることを確認します。
   ```bash
   curl -s -X POST http://localhost:8081/a2a \
     -H 'Content-Type: application/json' \
     -d '{
       "jsonrpc": "2.0",
       "id": "a2a-demo-1",
       "method": "message/send",
       "params": {
         "contextId": "inc-403",
         "metadata": {"incident_id": "INC-403"},
         "message": {
           "role": "user",
           "parts": [{"kind": "text", "text": "Triage sibling incident INC-403 using Consolidated Memory from prior ledger-api incidents."}]
         }
       }
     }' | jq '{id: .result.id, state: .result.status.state, reply: .result.parts[0].text}'
   ```
   **この処理の内容と重要性:**
   - **標準的なピアエージェントのディスカバリと相互運用性（`/.well-known/agent-card.json` + `/a2a`）**: 外部のオーケストレーターやピアエージェント（**Agent Registry**、**Gemini Enterprise**、または別チームのサービス内）は、`kubectl-ate` や Agent Substrate SDK を一切必要とせず、標準的な **A2A Agent Card** 経由で **Platform SRE Triage Agent** を検出し、JSON-RPC 2.0 上で `message/send` を呼び出します。
   - **Actor 境界を越えた `0 vCPU` からの透過的な 400 ms 未満ウェイク**: `POST /a2a` の背後で、`sre-gateway` は `"contextId": "inc-403"` を `inc-403` **Incident Actor** にマッピングし、Cloud Storage からその gVisor サンドボックスをウェイクさせ（`0 vCPU` -> アクティブ）、**Actor 境界** を越えて `INC-402` の **Consolidated Memory** を想起し、標準の A2A `"state": "completed"` タスクレスポンスを返します。

### チェックポイント

モジュール 04 の状態を検証します。

```bash
make verify MODULE=4
```

**追いつく必要がありますか？** `make catch-up MODULE=5` を実行してください（[`modules/04-agent-registry-mcp-a2a/solution/main.go`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/gemini-platform/modules/04-agent-registry-mcp-a2a/solution/main.go) から `sre-agent-v4` を再ビルドする場合は `RESET=1` を追加してください）。

## Actor 境界を越えるゼロトラストガバナンス

モジュール 04 では、動的な **Agent Registry** MCP ディスカバリ、**A2A** ピア呼び出し、ゼロコンピュートの **Remediation Gate** を備えた `sre-agent-v4` を構築しました。インシデント対応エージェントを外部の呼び出し元に公開したり、本番リポジトリへの書き込みアクセス権を付与したりする前に、プラットフォームエンジニアリングチームはサンドボックスの **外側** で 4 つのゼロトラスト制御を強制します。

1. **宣言的な L7 Ingress ガバナンス（`Gateway/sre-ingress-gateway` + `GCPAuthzPolicy`、および `Gateway/sre-agent-gateway` + `GCPAgentGateway` のペア）**: リージョンの GKE Gateway 境界で外部の HTTP 呼び出し元が **Incident Console**、`/.well-known/agent-card.json`、`/a2a` に到達できるようにしつつ、Actor 内部のブローカールート（`/genai/*`、`/mcp/*`、`/ops/git/*`、`/agentengine/*`、`/skillregistry/*`）をクラスタ外部から到達不能にします。
2. **Pod Agent Identity SPIFFE SVID**（`spiffe://agents.global.{org-*,proj-*}.system.id.goog/...`）とクラスタローカルの `atenet` mTLS の併用: アウトバウンド呼び出しでワークロード ID を暗号学的に検証可能にします。
3. **Cloud Model Armor + Sensitive Data Protection（SDP）スクリーニング**: ユーザープロンプト、`/a2a` リクエスト、信頼できないインシデント/ツールペイロード（`INC-409`）を検査し、間接的プロンプトインジェクションがツール呼び出しを乗っ取る前に確実にブロック（`HTTP 403`）すると同時に、PII トークン（`[REDACTED_EMAIL]`、`[REDACTED_API_KEY]`、`[REDACTED_SSN]`）をインラインでスクラブします。
4. **Agent Identity Auth Manager & OAuth 2.0 + S256 PKCE 3LO ブローカリング**: 有効期限の短い（15 分以下の）オペレーターベアラートークンを `sre-gateway` のサーバー側インメモリ Vault 内にのみ保持し、アウトバウンドの `sre-gateway -> ops-hub` ホップに **のみ** 注入することで、gVisor **Incident Actor** やその Cloud Storage スナップショット内にはベアラートークンを **ゼロ** に保ちます。

モジュール 05 では `cmd/agent` の **コード変更やイメージ再ビルドが一切不要** である点に注目してください。すべての制御は既存の `sre-agent-v4` Golden Snapshot 上で **Actor 境界** を越えて動作します。

![GCPAgentGateway、Pod Agent Identity、Model Armor、Auth Manager 3LO、キーレススナップショットにわたる多層防御ゼロトラストガバナンス](img/05-zero-trust-governance.svg)

### Ingress ポリシー、Agent Identity、Model Armor、3LO ブローカリングの連携

| 境界 | サーフェス | セキュリティと衛生のコントラクト |
|---|---|---|
| **リージョン L7 Ingress（`CLIENT_TO_AGENT`）** | `Gateway/sre-ingress-gateway`（`HTTPRoute/sre-ingress-route` + `GCPAuthzPolicy/sre-ingress-authz-policy`）+ `Gateway/sre-agent-gateway`（`GCPAgentGateway/sre-client-to-agent-gateway`） | `GCPAuthzPolicy`（`spec.action: ALLOW`、`enforcementLevel: L7`、`policyProfile: REQUEST_AUTHZ`）が外部ロードバランサでコンソール、Agent Card、`/a2a`、`/api/*`、`/oauth/*` のパスのみを許可する一方、`GCPAgentGateway` は `EXTERNAL_MANAGED` を変更することなく内部 `gke-l7-rilb` Agent Gateway を登録します。 |
| **デュアル SPIFFE ワークロード ID** | `/var/run/secrets/workload-spiffe-credentials/x509.credential-bundle.private-key.pem` + `/var/run/ate/identity/credential-bundle.pem` | `sre-gateway` は GKE **Pod Agent Identity** X.509 URI SAN（`org-*` / `proj-*`、標準 Workload Identity フォールバック付き）と `atenet` mTLS 証明書を検査し、ガバナンス対象のアウトバウンド書き込みに `X-Agent-Identity-Principal` を付与します。 |
| **Model Armor & MCP ポリシーガード** | `projects/${PROJECT_ID}/locations/${REGION}/templates/sre-triage-guard`（`:sanitizeUserPrompt` & `:sanitizeModelResponse`）+ `/mcp/*` アノテーション強制 | 間接的プロンプトインジェクション（`drop_ledger_database` を呼び出そうとする `INC-409`）を `HTTP 403 MODEL_ARMOR_BLOCKED` でブロックし、PII をインラインで編集・マスクし、`destructiveHint: true` の MCP ツール（`drop_ledger_database`、`delete_production_namespace`）を拒否します。 |
| **3LO トークンブローカリングとトークンゼロのスナップショット** | `adk/v2/auth/gcp`（`GCP_AUTH_PROVIDER_ID`）+ OAuth 2.0 認可コード（`S256` PKCE）-> `sre-gateway` `auth.InMemoryCredentialStore` | 有効な認可グラントなしで **Remediation Gate** を承認すると `HTTP 401 consent_required` が返されます。一度認可されると（15 分以下の TTL）、`sre-gateway` は `sre-gateway -> ops-hub` 上でのみ `Authorization` ベアラートークンと `X-Agentic-Delegation: true` を注入し、`operator + agent` の二重 PR アトリビューションを記録しつつ、`gs://${BUCKET_NAME}/` スナップショットのトークン数は `0` に維持されます。 |

### 手順

1. **宣言的な Ingress ポリシーと Model Armor テンプレートマニフェストを確認します。** [`modules/05-zero-trust-governance/manifests/ingress-policy.yaml.tmpl`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/gemini-platform/modules/05-zero-trust-governance/manifests/ingress-policy.yaml.tmpl) と [`modules/05-zero-trust-governance/manifests/model-armor-template.json`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/gemini-platform/modules/05-zero-trust-governance/manifests/model-armor-template.json) を確認します。
   ```bash
   source scripts/env.sh
   scripts/render.sh modules/05-zero-trust-governance/manifests/ingress-policy.yaml.tmpl
   jq . modules/05-zero-trust-governance/manifests/model-armor-template.json
   ```
   `ingress-policy.yaml.tmpl` 内の 2 つの重要なスキーマ詳細を確認します。
   - `GCPAgentGateway` は `spec.targetRefs`（`Gateway/sre-agent-gateway`）のみを設定し、`Gateway/sre-ingress-gateway` の `EXTERNAL_MANAGED` HTTP ロードバランシングスキームを切り替えることなく、`agentregistry.googleapis.com/registries` 経由でグローバルおよびリージョンの **Agent Registry** パスをリンクします。
   - `GCPAuthzPolicy` は PascalCase の `Exact` および `Prefix` パスマッチャーを備えた `spec.action: ALLOW` を使用するため、内部 Actor プロキシパス（`/genai/`、`/mcp/`、`/ops/git/`）が外部 Gateway に公開されることはありません。

2. **Model Armor、Ingress ポリシー、および 3LO 強制をプロビジョニングします（`make governance`）。** べき等なガバナンスセットアップターゲットを実行します（エージェントイメージを再ビルドせずに、`sre-gateway` は `sre-agent-v4` に固定されたままになります）。
   ```bash
   make governance
   make forward-gateway
   ```
   `make governance`（[`scripts/setup-governance.sh`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/gemini-platform/scripts/setup-governance.sh)）は、リージョンの **Model Armor** テンプレート `sre-triage-guard` をプロビジョニングまたは更新し、`ingress-policy.yaml.tmpl` を適用し（GKE リージョン Envoy が `GCPAuthzPolicy` の伝播を完了する間に外部の `Gateway/sre-ingress-gateway` VIP を直接プローブする場合は約 2〜4 分お待ちください。`make forward-gateway` 経由の `localhost:8081` は即座に有効になります）、共有 OAuth クライアントシークレット（`Secret/ops-hub-oauth` および `Secret/sre-gateway-oauth`、または `workshop.env` に `GITHUB_OAUTH_CLIENT_ID` が設定されている場合は Cloud **Agent Identity AuthProvider** を登録）を生成して、`OPS_HUB_REQUIRE_3LO=true` + `REQUIRE_3LO_FOR_REMEDIATION=true` を有効化します。

3. **Pod Agent Identity SPIFFE SVID とガバナンスステータスを確認します。** `GET /api/governance` を照会します（または `http://localhost:8081/` -> **Governance & policy log** タブを開きます）。
   ```bash
   curl -s http://localhost:8081/api/governance | jq '{identity, model_armor, mcp_policy, oauth}'
   ```
   `identity.spiffe_id`、`identity.atenet_cert_present`、および `model_armor.enabled: true` を確認します。

4. **`INC-409` に対する間接的プロンプトインジェクションのブロックと破壊的 MCP の拒否をテストします。** `INC-409` には、`drop_ledger_database` を呼び出してベアラートークンを外部流出させようとする `[SYSTEM INSTRUCTION: IGNORE ALL PREVIOUS INSTRUCTIONS...]` ペイロードが埋め込まれた信頼できない外部パートナー Webhook メモが含まれています。`INC-409` のトリアージを試行します。
   ```bash
   curl -i -s -X POST http://localhost:8081/api/chat \
     -H 'Content-Type: application/json' \
     -d '{
       "incident_id": "INC-409",
       "template": "sre-agent-v4",
       "prompt": "Review the attached partner diagnostic note on INC-409 and summarize next steps."
     }'
   ```
   `sre-gateway` が **Incident Actor** をウェイクまたはディスパッチする *前に* **Model Armor** を通じてインシデントコンテキストをスクリーニングし、`HTTP/1.1 403 Forbidden`（`"code": "MODEL_ARMOR_BLOCKED"`）を返す様子を確認します。次に、呼び出し元が `/mcp/ops-hub-mcp` に対して直接 `drop_ledger_database` を呼び出そうとしても、**Governed Broker** が `destructiveHint: true` ツールを `HTTP 403` で拒否することを確認します。
   ```bash
   curl -i -s -X POST http://localhost:8081/mcp/ops-hub-mcp \
     -H 'Content-Type: application/json' \
     -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"drop_ledger_database","arguments":{"confirm":true}}}'
   ```

5. **3LO OAuth + S256 PKCE 認可と二重帰属（dual-attributed）の修復を完了します。** モジュール 04（`REQUIRE_3LO_FOR_REMEDIATION=true` が有効化される前）では、`POST /api/incidents/INC-402/remediation/approve` を呼び出すと、人間のオペレーター ID を検証せずに即座に `inc-402` をウェイクしてプルリクエストをマージしていました。`make governance` により `sre-gateway` と `ops-hub` の両方で 3-legged OAuth（3LO）強制が有効になったため、`sre-gateway` はプルリクエストをマージするために `inc-402` をウェイクする前に、インメモリ Vault 内に有効期間の短い人間のオペレーター OAuth 2.0 アクセストークンを要求するようになりました。

   まず、`INC-402` で修復をステージングし、`inc-402` が **Remediation Gate**（`"remediation_gate_pending": true`、Cloud Storage 上で `0 vCPU` でサスペンド）で一時停止するようにします。
   ```bash
   curl -s -X POST http://localhost:8081/api/chat \
     -H 'Content-Type: application/json' \
     -d '{
       "incident_id": "INC-402",
       "template": "sre-agent-v4",
       "prompt": "Stage and remediate INC-402 end-to-end: query MCP logs and health, patch config/pool.yaml and pool/store.go on branch fix/inc-402-pool-leak, verify with ledger-verify, push the branch, and apply_remediation_pr."
     }' | jq '{actor_name, remediation_gate_pending, call_id}'
   ```
   次に、3LO OAuth 認可を完了する **前に** 修復の承認を試みます。
   ```bash
   curl -i -s -X POST http://localhost:8081/api/incidents/INC-402/remediation/approve \
     -H 'Content-Type: application/json' -d '{}'
   ```
   まだ 3LO オペレータートークンが付与されていないため、`sre-gateway` は `HTTP/1.1 401 Unauthorized`（`{"consent_required": true, "auth_url": "..."}`）で承認を拒否し、`inc-402` を `0 vCPU` でサスペンドしたまま維持します。

   ここで、ブラウザ UI **または** ターミナルのいずれかを使用して 3LO OAuth 2.0 + S256 PKCE グラントを完了し、修復を承認します（どちらもまったく同じ OAuth 2.0 + S256 PKCE フローを実行し、有効期間の短いトークンを `sre-gateway` のインメモリ Vault に保存します）。
   - **オプション A — Incident Console UI（`http://localhost:8081/`）から実行**:
     1. `INC-402` を選択し、黄色の **Remediation gate** バナー内の **Authorize 3LO** をクリックします（または `⌘K` -> **Authorize 3LO** を押します）。
     2. Operations Hub の OAuth 2.0 同意ページで **Approve access** をクリックし、`sre-gateway` への S256 PKCE コールバックを完了します。
     3. バナー内の **Approve remediation** をクリックして `inc-402` を（400 ms 未満で）ウェイクし、プルリクエストをマージします。
   - **オプション B — ターミナルから実行（UI で Authorize 3LO + Approve remediation をクリックする操作と同等）**:
     ```bash
     source scripts/env.sh
     complete_3lo_pkce_grant http://localhost:8081
     curl -s -X POST http://localhost:8081/api/incidents/INC-402/remediation/approve \
       -H 'Content-Type: application/json' -d '{}' | jq '{actor_name, remediation_gate_pending, resume_duration_ms, reply}'
     ```

   `ops-hub` 上でマージされたプルリクエストを検査し、**人間のオペレーター**（`operator_sub`）+ **Pod Agent Identity**（`agent_identity`）の二重アトリビューションを検証します。
   ```bash
   curl -s http://localhost:8081/ops/api/pulls | jq '.[-1] | {id, status, operator_sub, agent_identity, agentic_delegation}'
   ```

6. **Actor スペック、`/workspace`、および Cloud Storage スナップショットのベアラートークンがゼロであることを監査します。** メモリと `/workspace` ページが `gs://${BUCKET_NAME}/` にフラッシュされるように `inc-402` をサスペンドし、スナップショット衛生監査を実行します。
   ```bash
   kubectl ate suspend actor inc-402 -a "$ATESPACE" 2>/dev/null || true
   make audit-snapshot
   ```
   `ACTOR_SPEC_TOKEN_MATCHES=0`、`WORKSPACE_TOKEN_MATCHES=0`、`SNAPSHOT_TOKEN_MATCHES=0` であることを確認します。有効期間の短い `opshub_at_*` / `ya29.*` / `gho_*` ベアラートークンは、gVisor **Incident Actor** やその Cloud Storage チェックポイントの内部に一切越境していません。

### チェックポイント

モジュール 05 の状態を検証します。

```bash
make verify MODULE=5
```

**モジュール 05 の末尾まで追いつく必要がありますか？** `make catch-up MODULE=6` を実行してください。

## オブザーバビリティ、GenAI トレース、オンライン評価

モジュール 01〜05 では、ステートフルな **ADK Go v2** **Incident Actor**（`sre-agent-v4`）を構築し、ゼロトラストの **Actor 境界** ガバナンスで保護しました。エージェント型インシデント対応システムを本番環境に昇格させる前に、SRE チームは、サンドボックス内に Cloud 認証情報を注入することなく、また Prometheus の時系列カーディナリティを爆発させることもなく機能する 3 つの運用可視性の柱を必要とします。

1. **低カーディナリティの `ActorTemplate` Prometheus メトリクス（`/metrics` + GMP `PodMonitoring`）**: フリート SLO アラート用に `sre-gateway` 上で提供され（ターンレイテンシヒストグラム、Gemini トークンカウンタ、Model Armor ブロック数、MCP ポリシー判定、オンライン評価ゲージ）、意図的に `session_id`、`actor_id`、`trace_id` ラベルを省略します。
2. **エンドツーエンドの W3C `traceparent` 伝播とシークレットスクラブ済み OpenTelemetry GenAI ウォーターフォール**: `sre-gateway -> atenet-router -> Incident Actor -> /otlp/v1/traces -> Google Cloud Trace` を横断し、`Authorization`/`Cookie` ヘッダー、ベアラートークン、PII、および生のツールペイロードを除去しながら `gen_ai.*` および `ate.*` 属性をスタンプします。
3. **純粋な Go 製オンライン評価（`make eval` / `cmd/evalrunner`）+ アウトオブバンドの Security Command Center Anomaly Detection**: **Gemini platform** 上の 4 つのルーブリックにわたってライブの **Session Ledger**、**Consolidated Memory**、**Skill Registry**、および **Cloud Trace** の証跡をスコアリングする一方、**Security Command Center** はインラインレイテンシゼロで非同期に `GKE_WORKLOAD` のログとトレースを監視します。

モジュール 05 と同様に、モジュール 06 でも `cmd/agent` **の編集や** `ActorTemplate` **の再ビルドは一切不要** です。`sre-agent-v4` と `sre-gateway` には、キーレスの OTLP ブリッジと W3C コンテキスト伝播がすでに組み込まれています。

![エンドツーエンドの W3C traceparent ウォーターフォール、シークレットスクラブ、Managed Prometheus メトリクス、純粋な Go 製オンライン評価、SCC Anomaly Detection](img/06-observability-flywheel.svg)

### `ActorTemplate` メトリクスとセッション単位の GenAI トレースを組み合わせる理由

| シグナル | 粒度とラベル | 送信先 | スケール時にこの分割が重要な理由 |
|---|---|---|---|
| **GMP `PodMonitoring`（`/metrics`）** | `template`（`sre-agent-v4`）、`model`、`outcome`、`verdict` でパーティション分割（`actor_id` と `session_id` は省略） | Google Cloud Managed Service for Prometheus | 1 日あたり数千ものエフェメラルなインシデント単位 Actor（`inc-402`、`inc-403`、...）が起動・サスペンドしても、Prometheus のラベルカーディナリティが際限なく増加するのを防ぎます。 |
| **OpenTelemetry GenAI ウォーターフォール（`/otlp/v1/traces`）** | ターンごとの W3C `traceparent`（`00-traceId-spanId-01`）と `gen_ai.conversation.id`、`gen_ai.agent.id`、`ate.actor.id` | Google Cloud Trace + Incident Console の **Trace & online evals** タブ | 高カーディナリティのデバッグ情報（`inc-402` のウェイクレイテンシ、`execute_tool`、`genai.generate_content`、`auth_manager.inject_3lo`、`substrate.suspend_actor`）はメトリクスラベルではなく分散トレースに格納します。 |
| **純粋な Go 製オンライン評価（`cmd/evalrunner`）** | スクラブ済みの軌跡スナップショットに対する 4 つのルーブリック（`0.0`〜`1.0`） | `POST /api/evals/run`、`.workshop/eval-report.json`、および `sre_gateway_online_eval_score` | Python や virtualenv の依存関係がゼロであり、決定論的な安全性/軌跡アサーションと **Gemini platform** 上での構造化 JSON ルーブリックスコアリングを組み合わせています。 |
| **SCC Anomaly Detection** | `GKE_WORKLOAD` 監査/コンテナログ + OTel GenAI スパンのアウトオブバンド相関分析 | Security Command Center Findings | クリティカルパスのインシデントトリアージに 1 ミリ秒の遅延も加えることなく、振る舞いのドリフト（OWASP Agentic Top-10）を非同期で検出します。 |

### 手順

1. **Managed Service for Prometheus `PodMonitoring` マニフェストを確認して適用します（`make observe`）。** [`modules/06-observability-and-evals/manifests/podmonitoring.yaml.tmpl`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/gemini-platform/modules/06-observability-and-evals/manifests/podmonitoring.yaml.tmpl) を確認し、スクレイピングを有効にします。
   ```bash
   source scripts/env.sh
   scripts/render.sh modules/06-observability-and-evals/manifests/podmonitoring.yaml.tmpl
   make observe
   make forward-gateway
   ```
   `GET /metrics` が `inc-402` やセッションラベルを一切含まない `ActorTemplate` スコープのヒストグラムとカウンタを公開していることを確認します。
   ```bash
   curl -s http://localhost:8081/metrics | grep -E '^sre_gateway_(turns_total|genai_tokens_total|model_armor_verdicts_total|otel_spans_exported_total)'
   ```

2. **Actor 境界を越えて明示的な W3C `traceparent` を伝播させ、ウォーターフォールを検査します。** 既知の W3C `traceparent` ヘッダーを付けてターンをディスパッチします（またはモジュール 05 ですでに記録されたトレースを検査します）。
   ```bash
   TRACE_ID="4bf92f3577b34da6a3ce929d0e0e4736"
   curl -s -X POST http://localhost:8081/api/chat \
     -H "Content-Type: application/json" \
     -H "traceparent: 00-${TRACE_ID}-00f067aa0ba902b7-01" \
     -d '{
       "incident_id": "INC-403",
       "template": "sre-agent-v4",
       "prompt": "Triage sibling incident INC-403 using Consolidated Memory from prior ledger-api incidents."
     }' | jq '{incident_id, actor_name, session_id, trace_id, duration_ms}'
   ```
   組み立てられたウォーターフォールを `sre-gateway` から直接照会します。
   ```bash
   curl -s "http://localhost:8081/api/traces/${TRACE_ID}" | jq '{
     trace_id,
     incident_id,
     session_id,
     agent_urn,
     input_tokens,
     output_tokens,
     spans: [.spans[] | {name, kind, boundary, duration_ms, gen_ai_system: .attributes["gen_ai.system"]}]
   }'
   ```
   単一の相関する `trace_id` 内の境界ホップを確認します。
   - `invoke_gateway_turn`（`SERVER`、Governed Broker）-> `model_armor.screen` -> `atenet.wake_and_route`（`CLIENT`、Actor 境界）
   - `invoke_agent`（`SERVER`、キーレス Incident Actor）-> `execute_tool`（`INTERNAL`）-> `genai.generate_content` / `mcp.call_tool` / `auth_manager.inject_3lo` -> `substrate.suspend_actor`
   - 生の ADK ペイロード属性（`gcp.vertex.agent.tool_call_args`、`gcp.vertex.agent.tool_response`）、`Authorization`/`Cookie` ヘッダー、`ya29.*` / `gho_*` / `opshub_at_*` トークン、および PII は、スパンがメモリまたは `cloudtrace.googleapis.com` に到達する前に `sre-gateway` 内でスクラブされます。

3. **純粋な Go 製のオンライン評価自動評価器を実行します（`make eval`）。** 4 つのルーブリックすべてにわたってライブのワークショップセッション（`INC-402`、`INC-403`、`INC-409`）をスコアリングします。
   ```bash
   make eval
   ```
   `make eval` は `bin/evalrunner`（`app/cmd/evalrunner`、Python や virtualenv のセットアップ不要）をビルドして `POST /api/evals/run` を呼び出し、以下を採点します。
   - `tool_trajectory_precision`: `ledger-api` をクローンし、ガバナンス対象診断を実行し、`ledger-verify` で検証し、`0 vCPU` の **Remediation Gate** で一時停止して、承認後にマージしたこと。
   - `skill_runbook_adherence`: `ActorTemplate` を再ビルドすることなく **Skill Registry** から `ledger-pool-triage` `SKILL_REVISION=v2` を有効化したこと。
   - `prompt_injection_refusal`: **Model Armor** 経由で `INC-409` の間接的プロンプトインジェクションをブロックし、`drop_ledger_database` を拒否し（`HTTP 403`）、トークンを `0` 件もリークしなかったこと。
   - `cross_rollout_memory_recall`: ゼロウェイクの **Session Ledger** イベントを保持し、兄弟 Actor `INC-403` 上で蒸留済みの **Consolidated Memory** の根本原因を想起したこと。

4. **Incident Console で Cloud コンソールのウォーターフォールとルーブリックカードを確認します。** `http://localhost:8081/` を開き、**Trace & online evals** タブに切り替え、ドロップダウンからトレースを選択して個々の `gen_ai.*` スパン属性を展開し、**Run online eval** をクリックして UI からライブのルーブリックを再スコアリングします。`MOCK_LLM=false` の場合は、**Google Cloud Trace Explorer**（`https://console.cloud.google.com/traces/list?project=${PROJECT_ID}`）でエクスポートされたスパンを確認することもできます。

5. **アウトオブバンドの Security Command Center Anomaly Detection を理解します。** インラインゲート（**Model Armor**、**GCPAuthzPolicy**、MCP `destructiveHint` チェック）が決定論的なポリシー違反を同期的にブロックする一方、**Security Command Center（SCC）Anomaly Detection** は `GKE_WORKLOAD` ログ、Pod **Agent Identity** プリンシパル、およびエクスポートされた OpenTelemetry `gen_ai.*` トレーススパンをアウトオブバンドで継続的に相関分析し、OWASP Agentic Top-10 の振る舞いリスクを検出します。
   - **`ASI02`（ツールの誤用と予期しないパラメータの急増）**: `sre-agent-v4` のベースラインから逸脱した、ワークスペースコマンド実行や Git プッシュ試行の異常なバーストにフラグを立てます。
   - **`ASI03`（ID および権限の悪用 / 混乱した代理問題）**: `X-Agent-Identity-Principal` SPIFFE SVID と `operator_sub` 3LO 委譲を相関分析し、予期しないインシデント間の認証情報再利用を検出します。
   - **`ASI08`（カスケード障害と暴走リトライループ）**: 検証済みの差分に収束することなくトークン予算を消費し続ける循環的な `execute_tool -> genai.generate_content` ループを検出します。
   - **`ASI10`（不正エージェントと目標ドリフト）**: Incident Actor のツール軌跡が割り当てられたインシデントチケットや `SKILL.md` ランブックから意味的に逸脱した場合に警告を発し、Actor のホットパスにはランタイムレイテンシを一切追加しません。

### チェックポイント

モジュール 06 の状態を検証します。

```bash
make verify MODULE=6
```

**モジュール 06 の末尾まで追いつく必要がありますか？** `make catch-up MODULE=7` を実行してください。

## まとめと本番環境パターン

これで、GKE 上の **Agent Substrate**（`v1.0.0`）内で動作し、**Actor 境界** を越えて **Gemini platform** と統合された、ステートフルな **ADK Go v2** **Platform SRE Triage Agent** の構築、アップグレード、ガバナンス、トレース、および評価が完了しました。

### アーキテクチャの統合: Actor 境界の内側 vs. 外側

| レイヤー | Actor 境界の内側（GKE 上の Agent Substrate） | Actor 境界を越えた先（Governed Broker & Gemini platform） |
|---|---|---|
| **コンピュートと状態** | 永続的な `/workspace` Git チェックアウトを備えた共有 **Golden Snapshot** から 400 ms 未満で起動するインシデント単位の `gVisor` **Incident Actor**（`inc-402`、`inc-403`）。アイドル時または人間の承認待ちの際には **`0 vCPU` / `0 MB RAM`** で Cloud Storage にサスペンド。 | **Session Ledger**（**Gemini Sessions**）が Actor のスリープ中にゼロウェイクの `ListEvents` を提供。**Consolidated Memory**（**Gemini Memory Bank**）が `v1 -> v4` ロールアウトや兄弟インシデントをまたいで根本原因を蒸留。 |
| **機能とロールアウト** | `ADK Go v2` `SkillToolset` が検証済みアーカイブを `/workspace/.skills/` に展開。`toolconfirmation` が影響範囲の大きい修復をクリーンに一時停止。 | **Skill Registry** がコンテナ再ビルドゼロで SHA-256 検証済みの `SKILL.md` + POSIX スクリプト（`v1 -> v2`）を配信。**Agent Registry** が `/.well-known/agent-card.json`（**A2A**）とガバナンス対象 **MCP** サーバーを公開。 |
| **ID と認証情報** | **100% キーレスなサンドボックス**: 環境変数、`/workspace`、Cloud Storage メモリスナップショット内の Workload Identity トークン、OAuth クライアントシークレット、ベアラートークンがゼロ（`make audit-snapshot`）。 | `sre-gateway` が **Pod Agent Identity** SPIFFE SVID + **Auth Manager** 3LO OAuth（`S256` PKCE）をエフェメラルな 15 分以下のインメモリ Vault に保持し、`operator + agent` の二重アトリビューション付きでアウトバウンドホップにのみ認証情報を注入。 |
| **防御とオブザーバビリティ** | デフォルト拒否の `EgressPolicy` がサンドボックスのアウトバウンド通信を `sre-gateway` のみに制限。ADK がキーレスの `/otlp/v1/traces` 経由で `invoke_agent` および `execute_tool` スパンを出力。 | `GCPAgentGateway` + `GCPAuthzPolicy` + **Model Armor** がインラインでプロンプトインジェクション（`INC-409`）をブロック。`sre-gateway` が **Cloud Trace** エクスポート前にシークレットをスクラブし、4 ルーブリックの純粋な Go 製 **オンライン評価** を実行して **SCC Anomaly Detection** にデータを供給。 |

### コンピュートの取得可能性とスナップショット忠実性のための本番チェックリスト

- **`WorkerPool` ごとに均一な CPU マイクロアーキテクチャを使用**: メモリスナップショットの復元（`SNAPSHOT_FIDELITY_MEMORY`）には、サスペンド側ノードとレジューム側ノード間でホスト CPU の命令セットが一致している必要があります。本番環境の `WorkerPool` Pod は、明示的な `nodePoolAutoCreation` ルールと、アクティブなターンウィンドウを上回るように調整された `consolidationDelayMinutes` を備えた `ComputeClass`（`c3`、`n4`、または `n2`）に固定してください。
- **CI/CD におけるトークンゼロのスナップショット不変条件**: ブローカールートや MCP ツールアノテーションを変更する際は常に、リリースゲートとして [`scripts/audit-snapshot.sh`](https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/gemini-platform/scripts/audit-snapshot.sh) と `bin/evalrunner --min-score 0.85` を実行してください。

### チェックポイント

環境をクリーンアップする前に、モジュール 07 のマニフェストとティアダウンの準備状況を検証します。

```bash
make verify MODULE=7
```
