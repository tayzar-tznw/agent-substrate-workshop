# セッション台帳（Session Ledger）と統合メモリ (15 min)

モジュール 01 では、キーレスの **Incident Actor**（`sre-agent-v1`）が `ledger-api.git` を `/workspace` にクローンし、`INC-402` を診断して、Cloud Storage 内で `0 vCPU` にサスペンドしました（`SNAPSHOT_FIDELITY_MEMORY`）。このモジュールでは、単一のサンドボックスチェックポイントの外側で起きる課題を解決します。構造化されたターンイベントをマネージドな **Session Ledger**（**Gemini Sessions**）に永続化してゼロウェイク（`0 vCPU`）で検査できるようにし、`ActorTemplate`（`v1` -> `v2`）のロールアウト後も存続して兄弟 Incident Actor（`inc-403`）へ引き継がれる **Consolidated Memory（統合メモリ）**（**Gemini Memory Bank**）を抽出します。

![生の Cloud Storage スナップショット、Gemini Sessions ゼロウェイク台帳、および Gemini Memory Bank 想起を比較する 3 層状態モデル](../img/02-sessions-and-memory.svg)

## スナップショット vs. Session Ledger vs. Consolidated Memory

Agent Substrate の Cloud Storage チェックポイントと **Gemini platform** の状態サービスは、ステートフルなエージェント運用の異なるレイヤーを解決します。

| レイヤー | 存在場所 | 保持される内容 | ライフサイクルと可視性 |
|---|---|---|---|
| **GCS RAM + `/workspace` スナップショット** (`SNAPSHOT_FIDELITY_MEMORY`) | **Actor 境界** の内側（`gs://${BUCKET_NAME}`） | クローンされた Git ワーキングツリー、展開された診断スクリプト、ステージングされたコミット、およびインプロセスメモリ | 1 つの `Actor` と 1 つのイミュータブルな `ActorTemplate` にスコープが限定され、`/workspace` 内の読み取りにはワーカースロットの起動が必要 |
| **Session Ledger** (**Gemini Sessions**) | **Actor 境界** の外側（`sre-gateway/agentengine` 経由） | 順序付き `session.Event` ログ: オペレータープロンプト、ADK ツール呼び出し/結果、スコープ付き `StateDelta` 更新 | Actor が `SUSPENDED` のまま `0 vCPU` で照会可能。`v1` -> `v2` テンプレート置換後も存続 |
| **Consolidated Memory（統合メモリ）** (**Gemini Memory Bank**) | **Actor 境界** の外側（`sre-gateway/agentengine` 経由） | 完了したターン後に抽出される蒸留済みの根本原因および運用ランブックのファクト（`AddSessionToMemory`） | アップグレードされたテンプレート（`sre-agent-v2`）や兄弟 Incident Actor（`inc-402` -> `inc-403`）間で共有 |

`app/cmd/agent` は **100% キーレス** のままであるため、`brokerclient.NewSessionService` と `brokerclient.NewMemoryService` は HTTP 経由で `sre-gateway/agentengine/*` と排他的に通信します。サンドボックスの外側では、`sre-gateway` はプロビジョニングされた `ReasoningEngine` ランタイム（`.workshop/reasoning-engine-id` から取得）に委譲する際に Workload Identity / Pod **Agent Identity** 認証情報を付与し、ランタイムなしでの実行時にも同期された耐久性のあるブローカー台帳を維持します。

## 手順

1. **Cloud Shell エディタで `app/cmd/agent/main.go` を開き、`WORKSHOP(module-2)` を完了します。** Cloud Shell で以下のコマンドを実行してエディタで `app/cmd/agent/main.go` を開きます。
   ```bash
   cloudshell edit app/cmd/agent/main.go
   ```
   `app/cmd/agent/main.go` 内で `buildRunner` 関数全体（`func buildRunner(...)` から対応する閉じ括弧 `}` まで）を選択し、以下の完全な `buildRunner` 関数で置き換えて保存します（`Ctrl+S` または `Cmd+S`。Cloud Shell エディタの Go ツールと `make build-agent` が Go の `import` ブロックを自動的に更新します）。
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
   - `brokerclient.NewSessionService(cfg.BrokerURL, nil)` は、すべての ADK `session.Event`（ユーザープロンプト、ツール呼び出し、ツールレスポンス、および `StateDelta` 更新）を Actor 境界を越えて `sre-gateway/agentengine/sessions`（**Gemini Sessions**）へストリーミングし、オペレーターが Actor が `SUSPENDED` のまま `0 vCPU` でターン履歴を検査できるようにします。
   - `brokerclient.NewMemoryService(cfg.BrokerURL, nil)` と `brokerclient.NewMemoryConsolidationPlugin(sessionSvc, memorySvc)` は、各ターン完了後に自動的に `AddSessionToMemory` を呼び出し、検証済みの根本原因の事実を **Gemini Memory Bank** へ蒸留します。
   - `preloadmemorytool.New()` と `loadmemorytool.New()` により、アップグレードされたテンプレート（`sre-agent-v2`）や兄弟 Incident Actor（`inc-403`）は、Git リポジトリを再クローンすることなく過去の `ledger-api` の根本原因を想起できるようになります。

2. **`sre-agent-v2` をビルドして Golden Snapshot をウォーム化し、`sre-gateway` 上で `v2` テンプレートをロールアウトします。** `modules/02-sessions-and-memory/manifests/template-v2.yaml.tmpl` を確認し、`ko` で更新されたエージェントイメージをビルドして `ActorTemplate/sre-agent-v2` を作成します。
   ```bash
   source scripts/env.sh
   make build-agent
   scripts/render.sh modules/02-sessions-and-memory/manifests/template-v2.yaml.tmpl | kubectl ate create actor-template -f -
   until kubectl ate get actor-template sre-agent-v2 -a "$ATESPACE" -o json 2>/dev/null | jq -e '.status.goldenSnapshotStatus | (.goldenTag.name // .errorMessage)' >/dev/null; do sleep 2; done
   kubectl ate get actor-template sre-agent-v2 -a "$ATESPACE"
   ```
   `sre-gateway` が `sre-agent-v2` を指すように設定し（バックグラウンドのランタイムブートストラップが完了していれば `.workshop/reasoning-engine-id` も自動的に読み込まれます）、ローカルポートフォワードを再接続します。
   ```bash
   DEFAULT_ACTOR_TEMPLATE=sre-agent-v2 make gateway
   make forward-gateway
   ```

3. **`sre-agent-v2` を使用して `INC-402` の調査ターンをディスパッチし、Session Ledger を記録します。** 以下の `curl` コマンドを実行して、テンプレート `sre-agent-v2` 上の `inc-402` にターンを送信します。
   ```bash
   curl -s -X POST http://localhost:8081/api/chat \
     -H 'Content-Type: application/json' \
     -d '{
       "incident_id": "INC-402",
       "template": "sre-agent-v2",
       "prompt": "Investigate INC-402 by cloning ledger-api into /workspace, inspecting config/pool.yaml and pool/store.go, and running ledger-verify."
     }' | jq '{actor_name, template, workspace_cloned: .workspace.cloned, tool_steps: [(.tool_steps // [])[].name]}'
   ```
   最初の `sre-agent-v2` ターン（`/workspace/ledger-api` が空の状態で開始される場合）に期待される出力:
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
   *(以前のターンで `sre-agent-v2` 上の `inc-402` がすでに `/workspace/ledger-api` をクローンし、ファイル検査を Session Ledger に記録していた場合、`preload_memory` がそれらの事実をプロンプトに自動注入するため、`workspace_cloned` は `true` のまま `tool_steps` は `["run_workspace_command"]` を実行するだけで済みます:)*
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
   - `template: "sre-agent-v2"` および `workspace_cloned: true`: `inc-402` が `/workspace/ledger-api` をチェックアウトした状態で、アップグレードされた `sre-agent-v2` ADK Go v2 Runner を実行していることを確認します。*(もし `workspace_cloned: false` かつ `tool_steps: []` と表示された場合は、`make build-agent` の前に `app/cmd/agent/main.go` が保存されていません。Cloud Shell エディタで `app/cmd/agent/main.go` を保存し、手順 2 を再実行してください。)*
   - **`sre-agent-v1` -> `sre-agent-v2` が生のメモリスナップショットを置き換えた理由に注目**: Agent Substrate では、RAM チェックポイントがそのテンプレートの正確なコンテナイメージとカーネル状態に紐づくため、`Actor` の `actorTemplate` 参照はイミュータブルです。`inc-402` を `sre-agent-v1` -> `sre-agent-v2` にアップグレードすると、`sre-agent-v1` Actor は `sre-agent-v2` の Golden Snapshot から復元された新しい `sre-agent-v2` サンドボックスに置き換わりました。
   - **サンドボックスの外側への永続化**: このターンの間に、`Runner.Run` はすべてのプロンプト、ツール呼び出し、モデル応答を `sre-gateway/agentengine/sessions:appendEvent` 経由で **Session Ledger** にストリーミングし、`NewMemoryConsolidationPlugin` は `AddSessionToMemory` を呼び出して `INC-402` の検証済み根本原因（`config/pool.yaml` の `MAX_OPEN_CONNS=2`、`IDLE_TIMEOUT_SECONDS=0`、および `pool/store.go` の `rows.ValidateChecksum()` の前に `defer rows.Close()` が欠落している点）を **Consolidated Memory** へ蒸留しました。

4. **`0 vCPU` で Session Ledger を監査します（ゼロウェイク検査）。** `inc-402` をサスペンドし（またはアイドルサスペンダーが動作するまで `15s` 待ち）、ワーカースロットをゼロ消費していることを確認します。
   ```bash
   kubectl ate suspend actor inc-402 -a "$ATESPACE"
   kubectl ate get actors -a "$ATESPACE"
   ```
   次に、`sre-gateway` 経由で `inc-402` の構造化ターン履歴を照会し、Actor が `SUSPENDED` のままであることを検証します。
   ```bash
   curl -s http://localhost:8081/api/ledger/sessions/inc-402 | jq '{session_id, actor_state, compute_badge, event_count, events: [(.events // [])[] | {kind, author, summary}]}'
   kubectl ate get actor inc-402 -a "$ATESPACE" -o json | jq -r '.status.state'
   ```
   `actor_state` が `"SUSPENDED"`（"Suspended · 0 vCPU · <400ms wake"）である一方、`event_count` と `events` が Actor を起動することなく **Session Ledger** から直接ユーザープロンプト、ツール呼び出し、モデル応答の完全な順序付きログを返している点に注目してください。
   `http://localhost:8081/sessions`（**Incident Console** 左ナビゲーションの **Session ledger & memory**）を開きます。
   - `inc-402` の **Inspect events** をクリックして各構造化プロンプト、ツール呼び出し、ツールレスポンスを展開しながら、**Actor compute** バッジが **Suspended · 0 vCPU · < 400ms wake** のままであることを確認します。
   - `/sessions` 下部の **Consolidated memory** 検索バー（例: `MAX_OPEN_CONNS` や `rows.Close` で検索）を使用して、ライブの `SearchMemory` 想起をテストします。

5. **ロールアウトを越えた存続と兄弟 Incident Actor（`INC-403`）での想起を実証します。** まず `inc-402` を削除してサンドボックスの `/workspace` と生のチェックポイントを完全に破棄し、削除完了を待ってから、新たにインスタンス化された `inc-402`（`sre-agent-v2`）に再クローンなしでメモリから `INC-402` を要約させます。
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
   - `workspace_cloned: false` かつ `tool_steps` に `clone_repo` が含まれない: 上で `inc-402` を削除したため、生の Cloud Storage `/workspace` スナップショットは破棄されました。それでも新しい `sre-agent-v2` インスタンスは Actor 境界を越えて **Session Ledger** 履歴と蒸留された **Consolidated Memory** のファクト（`MAX_OPEN_CONNS=2`、`IDLE_TIMEOUT_SECONDS=0`、`max_open_conns: 32`、`idle_timeout_seconds: 30`）の両方を回復し、`ledger-api.git` をクローンせずに即座に回答します。

   次に、`INC-403` 用のまったく新しい兄弟 Incident Actor（`inc-403`）をディスパッチします（**SRE triage agent** ペインで **Recall memory (INC-403)** プリセットチップをクリックして **Send** を押すか、`curl` 経由で実行します）。
   ```bash
   curl -s -X POST http://localhost:8081/api/chat \
     -H 'Content-Type: application/json' \
     -d '{
       "incident_id": "INC-403",
       "template": "sre-agent-v2",
       "prompt": "Triage sibling incident INC-403 using Consolidated Memory from prior ledger-api incidents."
     }' | jq '{actor_name, template, tool_steps: [(.tool_steps // [])[].name], reply}'
   ```
   `inc-403` は、**Actor 境界** を越えて `preload_memory`（ランタイムツール呼び出しなしで蒸留されたメモリをプロンプトに注入）および/または `load_memory` 経由で統合された `INC-402` のプールサイジングとカーソルリークのファクトを想起し、リポジトリのクローンを繰り返すことなく `INC-403` を即座に診断します。

## チェックポイント

モジュール 02 の状態を検証します。

```bash
make verify MODULE=2
```

**追いつく必要がありますか？** `make catch-up MODULE=3` を実行してください（`modules/02-sessions-and-memory/solution/main.go` から `sre-agent-v2` を再ビルドする場合は `RESET=1` を追加してください）。

次へ: [Skill Registry による動的なプロシージャルスキル](../03-skill-registry/README.md)
