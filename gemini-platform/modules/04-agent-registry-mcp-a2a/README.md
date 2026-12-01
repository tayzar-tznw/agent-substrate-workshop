# Agent Registry によるディスカバリとゼロコンピュート修復ゲート (14 min)

モジュール 01〜03 では、**Incident Actor** が `ledger-api.git` を `/workspace` にクローンし、**Consolidated Memory（統合メモリ）** を想起し、**Skill Registry** から `SHA-256` で検証された **Procedural Skills** を実行しました。本番環境の SRE トリアージにはさらに、ライブのオブザーバビリティツール（Cloud Logging、GKE ワークロードのヘルス状態、Operations Hub）と、修復プルリクエストを `main` にマージする前の厳格な Human-in-the-Loop（人間による確認）境界が必要です。

モジュール 04 では、**Agent Registry**（`google.golang.org/adk/v2/agentregistry`）からガバナンス対象の **MCP** サーバーを動的に検出し、**A2A**（`/.well-known/agent-card.json` + `/a2a`）経由で **Platform SRE Triage Agent** を公開し、ADK Go v2 の `RequireConfirmation: true` による **修復ゲート（Remediation Gate）** を組み込むことで、モジュール 06 まで使用する最終的な **Incident Actor** イメージ `sre-agent-v4` をビルドします。これにより、`inc-402` は人間の承認を待つ間 Cloud Storage 上で **0 vCPU** にチェックポイントし、**400 ミリ秒未満** でレジュームして検証済みの修正をマージできるようになります。

![Agent Registry の A2A と MCP のディスカバリ、およびゼロコンピュート修復ゲートのサスペンドとレジュームフロー](../img/04-remediation-gate.svg)

## Agent Registry、A2A、ゼロコンピュート修復ゲートの連携

| 機能 | サーフェス | セキュリティとコンピュートのコントラクト |
|---|---|---|
| **GKE 自動登録と A2A Agent Card** | `Deployment/sre-gateway`（`registry.gke.io/functional-type: "AGENT"`、`a2a-protocol.org/agent-card`）+ `GET /.well-known/agent-card.json` & `POST /a2a` | GKE **Agent Registry** が `Platform SRE Triage Agent` のメタデータを自動的に取り込み、ピアオーケストレーターが **Governed Broker** を介して JSON-RPC 2.0 上で `message/send` と `tasks/get` を呼び出します。 |
| **動的 MCP ディスカバリ (`adk/v2/agentregistry`)** | `brokerclient.NewAgentRegistryClient` + `brokerclient.DiscoverMCPToolsets` -> `sre-gateway/mcp/{logging-mcp,container-mcp,ops-hub-mcp}` | キーレスの **Incident Actor** が起動時に MCP サーバーとツールの安全性アノテーション（`readOnlyHint`、`destructiveHint`）を検出し、`sre-gateway` がサンドボックス外でクラウド認証情報を付与して未承認の `destructiveHint: true` ツールをブロックします（`HTTP 403`）。 |
| **ゼロコンピュート修復ゲート (`0 vCPU` -> 400 ms 未満での起動)** | `brokerclient.NewRemediationTools`（`push_git_branch` + `RequireConfirmation: true` 付き `apply_remediation_pr`）+ `POST /api/incidents/INC-402/remediation/{approve,reject}` | モデルが `apply_remediation_pr` を呼び出すと、ADK は `adk_request_confirmation` を **Gemini Sessions** に出力して `/turn` をクリーンに終了し、`sre-gateway` は即座に `ateapi.SuspendActor`（GCS で `0 vCPU`）を呼び出します。承認されると `inc-402` は `/workspace/ledger-api` を保持したまま 400 ms 未満で起動し、`fix/inc-402-pool-leak` をマージして `ledger-api` の `/healthz` を `200 OK` に復旧します。 |

## 手順

1. **`sre-gateway` 上の A2A Agent Card と Agent Registry カタログを確認します。** `sre-gateway` のポートフォワードが実行中であることを確認し、`/.well-known/agent-card.json` と `/api/catalog` を確認します。
   ```bash
   source scripts/env.sh
   make forward-gateway
   curl -s http://localhost:8081/.well-known/agent-card.json | jq '{name, version, url, skills: [.skills[].id]}'
   curl -s http://localhost:8081/api/catalog | jq '{agents: [.agents[].displayName], mcp_servers: [.mcp_servers[] | {id: .mcpServerId, tools: [.tools[] | {name, readOnly: .annotations.readOnlyHint, destructive: .annotations.destructiveHint}]}]}'
   ```
   `http://localhost:8081/catalog`（**Incident Console** の **Skill & agent catalog**）を開き、`SHA-256` **Procedural Skills** とともに **Agent Registry · A2A agents** および **Agent Registry · governed MCP servers** テーブルを確認します。`query_service_error_logs` と `get_deployment_health` には緑色の `readOnlyHint` ピルが付き、`apply_remediation_pr`、`delete_production_namespace`、`drop_ledger_database` には赤色の `destructiveHint` ピルが付いている点に注目してください。

2. **Cloud Shell エディタで `app/cmd/agent/main.go` を開き、`WORKSHOP(module-4)` を完了します。** Cloud Shell で以下のコマンドを実行して `app/cmd/agent/main.go` を開きます。
   ```bash
   cloudshell edit app/cmd/agent/main.go
   ```
   `app/cmd/agent/main.go` 内で `buildRunner` 関数全体（`func buildRunner(...)` から対応する閉じ括弧 `}` まで）を選択し、以下の完全な `buildRunner` 関数で置き換えて保存します（`Ctrl+S` または `Cmd+S`。あるいは `modules/04-agent-registry-mcp-a2a/solution/main.go` と比較してください）。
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
   - `brokerclient.NewRemediationTools(cfg.BrokerURL, cfg.WorkspaceDir, nil)` は、`push_git_branch`（検証済みの `/workspace/ledger-api` 修正ブランチを `sre-gateway/ops/git/ledger-api.git` 経由でプッシュします）と、ADK Go v2 の `RequireConfirmation: true` **修復ゲート** を設定した `apply_remediation_pr` を登録します。これにより、人間のオペレーターが承認するまで Actor は一時停止し、Cloud Storage 内で `0 vCPU` にサスペンドします。
   - `brokerclient.NewAgentRegistryClient(...)` と `brokerclient.DiscoverMCPToolsets(...)` は起動時に `sre-gateway` 経由で **Agent Registry** に問い合わせ、サンドボックス内にクラウド認証情報をマウントすることなく、ガバナンス対象の MCP ツールセット（`logging-mcp`、`container-mcp`、`ops-hub-mcp`）をエージェントにアタッチします。

3. **`sre-agent-v4` をビルドし、その Golden Snapshot をウォーム化します。** ワークショップ最終版のエージェントイメージをビルドし、`modules/04-agent-registry-mcp-a2a/manifests/template-v4.yaml.tmpl` を登録して、新規インシデントのデフォルトが `sre-agent-v4` になるよう `sre-gateway` を更新します。
   ```bash
   make build-agent
   scripts/render.sh modules/04-agent-registry-mcp-a2a/manifests/template-v4.yaml.tmpl | kubectl ate create actor-template -f -
   until kubectl ate get actor-template sre-agent-v4 -a "$ATESPACE" -o json 2>/dev/null | jq -e '.status.goldenSnapshotStatus | (.goldenTag.name // .errorMessage)' >/dev/null; do sleep 2; done
   kubectl ate get actor-template sre-agent-v4 -a "$ATESPACE"
   DEFAULT_ACTOR_TEMPLATE=sre-agent-v4 make gateway
   make forward-gateway
   ```
   モジュール 01〜03 の古い `inc-402` Actor が `$ATESPACE` に存在する場合は、それを削除して破棄の完了を待ち、`INC-402` が `sre-agent-v4` からクリーンに起動するようにします（それまでの **Session Ledger** と **Consolidated Memory** は保持されます）。
   ```bash
   kubectl ate delete actor inc-402 -a "$ATESPACE" 2>/dev/null || true
   while kubectl ate get actor inc-402 -a "$ATESPACE" >/dev/null 2>&1; do sleep 1; done
   ```

4. **`INC-402` 上でエンドツーエンドの修復をトリガーし、即座に `0 vCPU` へサスペンドする様子を観察します。** 修復プロンプトを送信します（`http://localhost:8081/` の **SRE triage agent** ペインでチャット入力欄の上にある **Stage & remediate PR** プリセットチップをクリックするか `⌘K` 経由で選択して **Send** を押すか、`curl` で実行します）。
   ```bash
   curl -s -X POST http://localhost:8081/api/chat \
     -H 'Content-Type: application/json' \
     -d '{
       "incident_id": "INC-402",
       "template": "sre-agent-v4",
       "prompt": "Stage and remediate INC-402 end-to-end: query MCP logs and health, patch config/pool.yaml and pool/store.go on branch fix/inc-402-pool-leak, verify with ledger-verify, push the branch, and apply_remediation_pr."
     }' | jq '{actor_name, template, remediation_gate_pending, call_id, tool_name, branch: .workspace.branch, verify_ok: .workspace.verify_ok, tool_steps: [(.tool_steps // [])[].name]}'
   ```
   **Actor 境界** を越えて何が起きたかを確認します。
   - `inc-402` は `query_service_error_logs`（`logging-mcp`）と `get_deployment_health`（`container-mcp`）を照会し、ブランチ `fix/inc-402-pool-leak` 上で二重の修正（`config/pool.yaml` の `max_open_conns: 32`、`idle_timeout_seconds: 30` + `pool/store.go` の `ValidateChecksum` 前の `defer rows.Close()`）をステージングし、`ledger-verify` の終了コード `0` を確認して `fix/inc-402-pool-leak` を `ops-hub` にプッシュし、`apply_remediation_pr` を呼び出しました。
   - ADK Go v2 は **Session Ledger** に `adk_request_confirmation` を出力し、`sre-gateway` は **即座に** `inc-402` を Cloud Storage へサスペンド（`0 vCPU`）して、人間のレビューを待つ間 **WorkerPool** スロットを解放しました。
     ```bash
     kubectl ate get actor inc-402 -a "$ATESPACE"
     ```

5. **修復ゲートを承認し、400 ms 未満でのレジュームと `ledger-api` の復旧を検証します。** `http://localhost:8081/`（`Investigations`）を開きます。
   - **Actor `/workspace` checkout & staged diff** でステージングされた unified diff を確認し、`Suspended · 0 vCPU` バッジが付いた黄色の **Remediation gate paused · awaiting operator approval** バナーに注目します。
   - バナー内の **Approve remediation** をクリックします（または以下の `curl` コマンドを実行します）。
   ```bash
   curl -s -X POST http://localhost:8081/api/incidents/INC-402/remediation/approve \
     -H 'Content-Type: application/json' \
     -d '{}' | jq '{actor_name, remediation_gate_pending, resume_duration_ms, reply}'
   ```
   `atenet-router` は `/workspace/ledger-api` を保持したまま Cloud Storage から `inc-402` を復元し（400 ms 未満）、ADK は `/mcp/ops-hub-mcp` 経由で `apply_remediation_pr` を実行し、`ops-hub` は `PR-1` を `main` にマージして `ledger-api` をリロードします。これにより `INC-402` は `RESOLVED` に切り替わり、`Target service telemetry (ledger-api)` は緑色（`Healthy · SLO met`、`/healthz` `200 OK`）になります！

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
   **これが実現することとその重要性:**
   - **標準的なピアエージェントのディスカバリと相互運用性（`/.well-known/agent-card.json` + `/a2a`）**: 外部のオーケストレーターやピアエージェント（**Agent Registry**、**Gemini Enterprise**、または別チームのサービス内）は、`kubectl-ate` や Agent Substrate SDK を必要とせず、標準の **A2A Agent Card** を通じて **Platform SRE Triage Agent** を検出し、JSON-RPC 2.0 上で `message/send` を呼び出すことができます。
   - **Actor 境界を越えた `0 vCPU` からの透過的な 400 ms 未満ウェイク**: `POST /a2a` の背後で、`sre-gateway` は `"contextId": "inc-403"` を `inc-403` **Incident Actor** にマッピングし、Cloud Storage からその gVisor サンドボックスを起動し（`0 vCPU` -> アクティブ）、**Actor 境界** を越えて `INC-402` からの **Consolidated Memory** を想起して、標準の A2A `"state": "completed"` タスクレスポンスを返します。

## チェックポイント

モジュール 04 の状態を検証します。

```bash
make verify MODULE=4
```

**追いつく必要がありますか？** `make catch-up MODULE=5` を実行してください（`modules/04-agent-registry-mcp-a2a/solution/main.go` から `sre-agent-v4` を再ビルドする場合は `RESET=1` を追加してください）。

次へ: [Actor 境界を越えるゼロトラストガバナンス](../05-zero-trust-governance/README.md)
