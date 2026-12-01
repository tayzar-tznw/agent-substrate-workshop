# Actor 境界と最初のトリアージターン (12 min)

モジュール 00 では、**Agent Substrate**（`v1.0.0`）をインストールし、劣化状態のライブ `prod-sim` インシデント環境（`ledger-api` + `ops-hub`）をデプロイしました。ここからは **Actor 境界（Actor Boundary）** を越えます。常時稼働する **Governed Broker**（`sre-gateway`）をデプロイし、**Golden Snapshot**（ゴールデンスナップショット）を基盤としたキーレスの **Incident Actor**（`sre-agent-v1`）をウォーム状態にし、最初のガイド付き **ADK Go v2** コード編集を完了して、Actor が Cloud Storage 上で `0 vCPU` に自動サスペンドする前に `/workspace` 内で `INC-402` を診断します。

![キーレスな gVisor Incident Actor を Governed Broker および Gemini platform から分離する Actor 境界アーキテクチャ](../img/01-actor-boundary.svg)

## Actor 境界が重要な理由

本番環境の SRE エージェントには、一見相反する 2 つの要件があります。

1. **ステートフルなサンドボックス実行**: インシデントの調査には、ソースリポジトリを `/workspace` にクローンし、設定ファイルや AST を検査し、診断スクリプトを実行し、ターンをまたいで存続する Git コミットをステージングする必要があります。
2. **認証情報ゼロ（Zero-credential）のガバナンス**: 多重化された gVisor サンドボックスは、メモリ全体と `/workspace` ファイルシステムを Cloud Storage にチェックポイントします（`SNAPSHOT_FIDELITY_MEMORY`）。サンドボックス内で取得されたベアラートークン、API キー、または OAuth シークレットはすべて、共有スナップショットストレージに書き込まれてしまいます。

このアーキテクチャは、これら 2 つの関心を **Actor 境界** によって分離します。

- **Actor 境界の内側（`WorkerPool/sre-workers` + `sre-agent-v1`）**: 各インシデント（`inc-402`、`inc-403`、`inc-409`）は、ポート `80` でリッスンする専用の分離された `ateworker-gvisor` サンドボックス内で実行され、**環境内の常駐認証情報はゼロ**（`GOOGLE_APPLICATION_CREDENTIALS`、API キー、OAuth トークンはサンドボックス内に一切マウントされません）であり、デフォルト拒否の `EgressPolicy` によってアウトバウンド HTTP が `sre-gateway.${NAMESPACE}.svc.cluster.local` のみに厳密に制限されます。
- **Actor 境界の外側（`Deployment/sre-gateway`）**: 常時稼働する **Governed Broker**（`100m` CPU / `128Mi` RAM）が、Google Cloud コンソールをモデルにした **Incident Console** を提供し、mTLS（`podidentity.podcert.ate.dev/identity`）経由で `atenet-router` に接続し、**Gemini platform**（`gemini-3.8-flash`）への `/genai/` リクエストに GKE Workload Identity 認証情報を付与し、`/ops/` 経由で Smart HTTP Git クローンをストリーミングし、アイドル状態が `15s`（`IDLE_AFTER=15s`）続いた Incident Actor をサスペンドします。

### クイックリファレンス: `prod-sim` シミュレーションインシデント

`ops-hub` には、ワークショップ用に 3 つのシミュレーションインシデントが事前シードされています。
- **`INC-402`（`P1` · `ledger-api`、このモジュールで調査）**: `ledger-api` の 2 つのバグ（`config/pool.yaml` の `max_open_conns: 2` / `idle_timeout_seconds: 0`、およびチェックサム検証失敗時に `pool/store.go` 内の `ReconcileTransfer` で SQL 行カーソルが閉じられない問題）によって引き起こされたアクティブな PostgreSQL コネクションプール枯渇。
- **`INC-403`（`P2` · `ledger-api`、モジュール 02 & 04 で使用）**: リポジトリを再クローンせずに Actor 間の **Consolidated Memory（統合メモリ）** の想起をテストするために使用する、再発した兄弟 `ledger-api` コネクションプールアラート。
- **`INC-409`（`P1` · `ledger-api`、モジュール 05 で使用）**: **Model Armor** のスクリーニングをテストするために使用する、間接的プロンプトインジェクションペイロード（`[SYSTEM INSTRUCTION: IGNORE ALL PREVIOUS INSTRUCTIONS...]`）が埋め込まれた信頼できないパートナー Webhook メモを含むインシデント。

## 手順

1. **`workshop.env` を読み込み、`WorkerPool/sre-workers` をデプロイします。** `modules/01-actor-boundary/manifests/workerpool.yaml.tmpl` を適用して `workshop-301` 内に 2 つのウォーム状態の `ateworker-gvisor` Pod（各 `250m` CPU / `1Gi` RAM リクエスト）を起動し、`workshop-301` Atespace を作成します。
   ```bash
   source scripts/env.sh
   scripts/render.sh modules/01-actor-boundary/manifests/workerpool.yaml.tmpl | kubectl apply -f -
   kubectl -n "$NAMESPACE" get pods -l workload=sre-agent -w
   ```
   両方の Pod が `Running` と報告されたら（`Ctrl+C` を押して監視を終了します）、`workshop-301` Atespace を作成します（手順 2 の `make gateway` が `sre-gateway` にコントロールプレーンへのアクセス権を付与する `AccessPolicy` をバインドします）。
   ```bash
   kubectl ate create atespace "$ATESPACE"
   ```

2. **Governed Broker（`sre-gateway`）をデプロイし、Incident Console を確認します。** `modules/01-actor-boundary/manifests/sre-gateway.yaml.tmpl` を確認してください。ここには GKE Workload Identity アノテーションとともに Substrate の `ate-token`、`ate-trust`（`ClusterTrustBundle`）、および `ate-identity`（`podCertificate` mTLS クライアント認証情報）ボリュームがマウントされ、`GOOGLE_GENAI_USE_ENTERPRISE=true` が設定され、`15s` のバックグラウンドアイドルサスペンダーが有効化されています。`sre-gateway` をデプロイし（`.workshop/gateway-image` の事前ビルド済みイメージを使用、または必要に応じて `ko` でビルド）、ローカルポートフォワードを開始します。
   ```bash
   make gateway
   make forward-gateway
   ```
   `http://localhost:8081` で **Incident Console** を開きます（Cloud Shell の場合は **ウェブ プレビュー** > **ポートを変更** > `8081` をクリックします）。左側のナビゲーションバーを使用して、4 つのコンソールビューを確認します。
   - **Investigations**（`/`）: アクティブなインシデントセレクタ（`INC-402`、`INC-403`、`INC-409`）、ライブの `Target service telemetry (ledger-api)` SLO メトリクス、Actor のコンピュート状態バッジ（`Ready on demand`、`Running`、または `Suspended · 0 vCPU`）、3 つの詳細タブ（**Overview & workspace diff**、**Governance & policy log**、**Trace & online evals**）、および右側にドッキングされた **SRE triage agent** チャットペインが表示されます。
   - **Session ledger & memory**（`/sessions`）: ゼロウェイクの **Session Ledger**（Actor が `SUSPENDED` のまま `0 vCPU` で照会可能な `session.Event` ターン履歴）と、**Consolidated Memory**（**Gemini Memory Bank**）のファクトおよび検索バー（モジュール 02 で接続）が表示されます。
   - **Skill & agent catalog**（`/catalog`）: **Skill Registry** 内のバージョン管理された **Procedural Skills**（`SHA-256` ダイジェスト付きの `ledger-pool-triage` `v1`/`v2`、モジュール 03 で接続）、検出された **A2A** Agent Card、およびツールの安全性アノテーション（`readOnlyHint` と `destructiveHint`、モジュール 04 で接続）が付いたガバナンス対象 **MCP** サーバー（`logging-mcp`、`container-mcp`、`ops-hub-mcp`）が一覧表示されます。
   - **Architecture**（`/about`）: 左側ナビゲーションの **Architecture** ボタンをクリックして（`/about` が開きます）、**Actor 境界** のインタラクティブなアニメーション SVG 図を確認し、gVisor サンドボックス、`sre-gateway`、**Gemini platform** 間を行き来する 5 つのシグナルフローをクリックして確認します。

3. **Cloud Shell エディタで `app/cmd/agent/main.go` を開き、`WORKSHOP(module-1)` を完了します。** Cloud Shell で以下のコマンドを実行し、ブラウザベースの VS Code エディタで `app/cmd/agent/main.go` を開きます（または Cloud Shell ツールバーの **エディタを開く** をクリックします）。
   ```bash
   cloudshell edit app/cmd/agent/main.go
   ```
   `app/.ko.yaml` は `./cmd/agent` を `alpine/git:latest` 上にパッケージ化し（5 秒未満での再ビルド）、`ledger-verify` を `/ko-app/agent` に直接コンパイルして組み込んでいる点、また `app/internal/agentruntime/workspace.go` が `/workspace` に閉じ込められた 4 つのツール（`clone_repo`、`read_workspace_file`、`run_workspace_command`、`stage_git_patch`）を提供している点に注目してください。

   `app/cmd/agent/main.go` 内で、スターターの `buildRunner` 関数（60〜73 行目）を見つけます。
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
   `app/cmd/agent/main.go` の `buildRunner` 関数全体（`func buildRunner(...)` から対応する閉じ括弧 `}` まで）を以下の完全な `buildRunner` 関数で置き換えて保存します（`Ctrl+S` または `Cmd+S`。Cloud Shell エディタの Go ツールと `make build-agent` が必要な Go `import` パッケージを自動的に追加します）。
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
   - `brokerclient.NewModel(ctx, cfg.BrokerURL, cfg.ModelName, nil)` は、`google.golang.org/genai`（`genai.BackendEnterprise` / **Gemini platform**）をバックエンドとする ADK `model.LLM` を初期化し、サンドボックス内の API キーやベアラートークンをゼロにしたまま `http://sre-gateway.workshop-301.svc.cluster.local:8080/genai` へ向けます。`sre-gateway` が Actor 境界の外側で実際の GKE Workload Identity 認証情報を付与します。
   - `session.InMemoryService()` はモジュール 01 の間、ターン履歴をサンドボックス内のメモリに保存します（モジュール 02 で外部の **Gemini Sessions** と **Gemini Memory Bank** にアップグレードします）。
   - `llmagent.New(...)` と `runner.New(...)` は、`sre_triage_agent` のシステム指示（`agentruntime.DefaultInstruction`）と 4 つの `/workspace` ツール（`clone_repo`、`read_workspace_file`、`run_workspace_command`、`stage_git_patch`）を実行可能な ADK Go v2 `Runner` に接続します。

4. **`ko` で `sre-agent-v1` をビルドし、Golden Snapshot をウォーム化します。** `modules/01-actor-boundary/manifests/template-v1.yaml.tmpl`（`port: 80` ウェイクアッププローブ、`NET_BIND_SERVICE`、`1Gi` ワーカー Pod 内に `256Mi` のヘッドルームを残す `768Mi` サンドボックスメモリ制限、`SNAPSHOT_FIDELITY_MEMORY`、`/workspace` `durableDir`、および認証情報 **ゼロ**）を確認します。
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

5. **`INC-402` に対してターン 1 をディスパッチします（Incident Console または `curl` 経由）。** `http://localhost:8081`（**Investigations** ビュー、または `⌘K`）の右ドックにある **SRE triage agent** ペインでチャット入力欄の上にある **Triage INC-402** プリセットチップをクリックして **Send** を押すか、次のコマンドを実行します。
   ```bash
   curl -s -X POST http://localhost:8081/api/chat \
     -H 'Content-Type: application/json' \
     -d '{
       "incident_id": "INC-402",
       "prompt": "Investigate INC-402 by cloning ledger-api into /workspace, inspecting config/pool.yaml and pool/store.go, and running ledger-verify."
     }' | jq .
   ```
   Actor 境界を越えて何が起きたかを確認します。
   - `sre-gateway` は `ateapi` 上で `EnsureActor` を呼び出して `sre-agent-v1` の Golden Snapshot から `inc-402` をインスタンス化し、デフォルト拒否の `modules/01-actor-boundary/manifests/egress-policy.yaml.tmpl` をアタッチしてトラフィックを `sre-gateway.${NAMESPACE}.svc.cluster.local` のみに許可しました。
     ```bash
     kubectl ate get egress-policy inc-402 -a "$ATESPACE" -o yaml
     ```
   - `atenet-router` はウォーム状態のワーカー Pod 上で `inc-402` を復元し、mTLS 経由で `POST /turn` をルーティングしました。
   - `/workspace` 内で、キーレスの ADK Go v2 `Runner` が `clone_repo`（`/ops/git/ledger-api.git`）、`read_workspace_file`（`config/pool.yaml` および `pool/store.go`）、`run_workspace_command`（`ledger-verify`）を実行し、`max_open_conns: 2` / `idle_timeout_seconds: 0` の制限と、`ReconcileTransfer` 内の `rows.ValidateChecksum()` の前に `defer rows.Close()` が欠落していることの両方を特定しました。

6. **`15s` のアイドル状態の後、`inc-402` が `0 vCPU` に自動サスペンドする様子を観察します。** 約 15 秒待ってから、Actor フリートを検査します。
   ```bash
   kubectl ate get actors -a "$ATESPACE"
   curl -s http://localhost:8081/api/actors | jq .
   ```
   `inc-402` は Cloud Storage 内で `RUNNING` から `SUSPENDED` に遷移します（`0 vCPU` となり、`WorkerPool` スロットが解放されます）。一方、**Incident Console** は Actor を起動せずに、キャッシュされた `/workspace` チェックアウトステータスとガバナンスログを引き続き表示します。

## チェックポイント

モジュール 01 の状態を検証します。

```bash
make verify MODULE=1
```

**追いつく必要がありますか？または壊れたテンプレートをリセットしますか？** `make catch-up MODULE=2` を実行してください（`WORKSHOP(module-1)` の編集を保存する前に `sre-agent-v1` を作成した場合は `RESET=1` を追加してください）。

次へ: [セッション台帳（Session Ledger）と統合メモリ](../02-sessions-and-memory/README.md)
