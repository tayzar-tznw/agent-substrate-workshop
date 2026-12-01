# Skill Registry による動的なプロシージャルスキル (12 min)

モジュール 02 で `sre-agent-v1` -> `sre-agent-v2` をロールアウトしたことは、**Agent Substrate** の基本的な運用原則を示しました。コンテナイメージを編集するたびに新しい `ActorTemplate` が作成され、新しい **Golden Snapshot** がウォーム化され、既存のインシデントごとの RAM チェックポイントが置き換わります。チームが SRE ランブック（`SKILL.md`）や診断スクリプト（`*.sh`）をエージェントのコンテナイメージに直接焼き込むと、ランブックをわずかに調整するたびにイメージの再ビルドとフリート全体での **Golden Snapshot** の再生成（チャーン）が発生してしまいます。

モジュール 03 では、`ledger-pool-triage` を **Gemini platform** 上の **Skill Registry**（`agentregistry.googleapis.com`）にバージョン管理された **Procedural Skill（プロシージャルスキル）**（`agentskills.io` アーカイブ形式）としてパッケージ化し、ADK Go v2 の `SkillToolset`（`google.golang.org/adk/v2/tool/skilltoolset`）を `sre-agent-v3` に **一度だけ** 組み込み、**コンテナの再ビルドゼロ** かつ **Golden Snapshot チャーンゼロ** で実行時に `v1` -> `v2` をロールアウトすることで、運用手順をコンテナイメージから分離します。

![Golden Snapshot チャーンなしで Skill Registry から Incident Actor ワークスペースへ動的に Procedural Skill をロールアウトする図](../img/03-skill-registry.svg)

## `SkillToolset` と `RegistrySkillSource` が Actor 境界を越えて動作する仕組み

| ステップ | コンポーネント | セキュリティとライフサイクルのコントラクト |
|---|---|---|
| **1. パッケージ化と公開 (`make publish-skill REV=v1\|v2`)** | `scripts/publish-skill.sh` -> **Skill Registry** & `sre-gateway` | `SKILL.md` + `scripts/diagnose_pool.sh` から決定論的な `ZIP_STORED` アーカイブをビルドし、その `SHA-256` ダイジェストを計算してイミュータブルな `SkillRevision`（`gcloud alpha agent-registry skills --location=global`）を公開し、`defaultRevision` を更新します。 |
| **2. 段階的開示 (`available_skills` -> `load_skill`)** | ADK Go v2 `skilltoolset.New` + `brokerclient.NewSkillSource` | 各ターンにおいて、`RegistrySkillSource` はキーレスの `http://sre-gateway.${NAMESPACE}.svc.cluster.local:8080/agentregistry/skills` にアクティブな `defaultRevision` を問い合わせ、`load_skill` 経由で完全な `SKILL.md` 指示を読み込む前に軽量な `available_skills` XML カタログをモデルプロンプトへ注入します。 |
| **3. 整合性とアーカイブのハードニング** | `app/internal/brokerclient/skills.go` | `SKILL@REVISION` がまだ `/workspace/.skills/` に展開されていない場合、Actor は `sre-gateway` 経由で `.zip` をダウンロードし、ディスクに触れる前にメモリ内で `SHA-256` ダイジェストを検証し、zip-slip（`filepath.Clean` + セパレータプレフィックス）、シンボリックリンク、ファイル数（≤ 64）、および非圧縮サイズ（≤ 10 MiB）の上限を強制した上で、`/workspace/.skills/ledger-pool-triage/`（`scripts/*.sh` に `0755`）をアトミックに有効化します。 |
| **4. サンドボックス実行 (`run_workspace_command`)** | gVisor **Incident Actor** (`/workspace/ledger-api`) | 分離された `/workspace/ledger-api` Git チェックアウト内で、環境内の常駐クラウド認証情報ゼロの状態で `sh .skills/ledger-pool-triage/scripts/diagnose_pool.sh` を実行します。 |

## 手順

1. **`v1` および `v2` の Procedural Skill バンドルを確認し、`v1` を公開します。** `modules/03-skill-registry/skills/ledger-pool-triage/` 配下の 2 つのリビジョンを比較します。
   - `modules/03-skill-registry/skills/ledger-pool-triage/v1/SKILL.md` + `v1/scripts/diagnose_pool.sh`: `config/pool.yaml`（`max_open_conns`、`idle_timeout_seconds`、`acquire_timeout_ms`）を検査し、`SKILL_REVISION=v1` が刻印されたベースラインの飽和診断を出力します。
   - `modules/03-skill-registry/skills/ledger-pool-triage/v2/SKILL.md` + `v2/scripts/diagnose_pool.sh`: `config/pool.yaml` と Go ソースファイル（`pool/store.go`）の **両方** を検査して閉じられていない行カーソル（`ReconcileTransfer` 内で `defer rows.Close()` の前に `rows.ValidateChecksum()` がリターンする問題）を特定し、`SKILL_REVISION=v2` を刻印して出力します。

   `v1` をアクティブな `defaultRevision` として公開します。
   ```bash
   source scripts/env.sh
   make publish-skill REV=v1
   ```

2. **Cloud Shell エディタで `app/cmd/agent/main.go` を開き、`WORKSHOP(module-3)` を完了します。** Cloud Shell で以下のコマンドを実行して `app/cmd/agent/main.go` を開きます。
   ```bash
   cloudshell edit app/cmd/agent/main.go
   ```
   `app/cmd/agent/main.go` 内で `buildRunner` 関数全体（`func buildRunner(...)` から対応する閉じ括弧 `}` まで）を選択し、以下の完全な `buildRunner` 関数で置き換えて保存します（`Ctrl+S` または `Cmd+S`。Cloud Shell エディタの Go ツールと `make build-agent` は `// WORKSHOP(module-4):` を変更せずに `"google.golang.org/adk/v2/tool/skilltoolset"` を `import` ブロックに自動追加します）。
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
   - `brokerclient.NewSkillSource(cfg.BrokerURL, cfg.WorkspaceDir, nil)` はターンごとに `sre-gateway/agentregistry/skills` にアクティブな `defaultRevision` を問い合わせ、メモリ内で `.zip` バンドルの `SHA-256` ダイジェストを検証し、`SKILL.md` と `scripts/*.sh` を `/workspace/.skills/ledger-pool-triage/` にアトミックに展開します。
   - `skilltoolset.New(ctx, skilltoolset.Config{Source: skillSource})` は ADK Go v2 の `load_skill` ツールセットと段階的開示プロンプトカタログを登録するため、**Skill Registry** で `v1` -> `v2` に昇格させると、イメージの再ビルドゼロかつ **Golden Snapshot** のチャーンゼロで直後のターンから即座に反映されます。

3. **`sre-agent-v3` を一度だけビルドして Golden Snapshot をウォーム化し、`INC-402` 上で `v1` を実行します。** エージェントイメージをビルドし、`modules/03-skill-registry/manifests/template-v3.yaml.tmpl` を作成し、`sre-gateway` を `sre-agent-v3` に向けます。
   ```bash
   make build-agent
   scripts/render.sh modules/03-skill-registry/manifests/template-v3.yaml.tmpl | kubectl ate create actor-template -f -
   until kubectl ate get actor-template sre-agent-v3 -a "$ATESPACE" -o json 2>/dev/null | jq -e '.status.goldenSnapshotStatus | (.goldenTag.name // .errorMessage)' >/dev/null; do sleep 2; done
   kubectl ate get actor-template sre-agent-v3 -a "$ATESPACE"
   DEFAULT_ACTOR_TEMPLATE=sre-agent-v3 make gateway
   make forward-gateway
   ```
   `v2` のロールアウト時に変化しないことを検証できるよう、`sre-agent-v3` の **Golden Snapshot** タグを記録しておきます。
   ```bash
   SNAP_BEFORE="$(kubectl ate get actor-template sre-agent-v3 -a "$ATESPACE" -o json | jq -r '.status.goldenSnapshotStatus.goldenTag.name')"
   echo "Golden Snapshot tag: $SNAP_BEFORE"
   ```
   `sre-agent-v3` に `INC-402` に対して `ledger-pool-triage`（`v1`）を実行するよう求める調査ターンをディスパッチし、`diagnose_pool.sh` からの `skill_output` 行を抽出します。
   ```bash
   curl -s -X POST http://localhost:8081/api/chat \
     -H 'Content-Type: application/json' \
     -d '{
       "incident_id": "INC-402",
       "template": "sre-agent-v3",
       "prompt": "Run the ledger-pool-triage procedural skill against INC-402 and report the SKILL_REVISION findings."
     }' | jq '{actor_name, template, tool_steps: [(.tool_steps // [])[].name], skill_output: ([(.tool_steps // [])[] | (.result | fromjson? // {}) | select(.command == "sh") | .output | split("\n")[:-1]] | last // (.reply | split("\n")))}'
   ```
   期待される出力（`SKILL_REVISION=v1` — ベースラインの `config/pool.yaml` チェックのみ）:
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
   `v1`（`CHECK_SCOPE=pool_config_baseline`）は `config/pool.yaml`（`MAX_OPEN_CONNS=2`、`IDLE_TIMEOUT_SECONDS=0`）のみを検査し、閉じられていない行カーソルがないか Go ソースコードを検査 **しない** 点に注目してください。

4. **`v2` を公開し、再ビルドゼロでレジュームされた Incident Actor 上にホットリロードします。** `make build-agent` を実行したり `ActorTemplate/sre-agent-v3` を変更したりすることなく、リビジョン `v2` を公開して `defaultRevision` に昇格させます。
   ```bash
   make publish-skill REV=v2
   ```
   `http://localhost:8081/catalog`（**Incident Console** の **Skill & agent catalog**）を開き、`ledger-pool-triage` の **Inspect revisions** をクリックします。
   - **Skill revisions** ドロワーに両方のイミュータブルな `SHA-256` リビジョンピル（`v1` と `v2`）が表示され、`v2` がアクティブな `defaultRevision` としてマークされています。
   - ここで、既存の `inc-402` Actor に後続のターンを送信し、`skill_output` を手順 3 と比較します。
   ```bash
   curl -s -X POST http://localhost:8081/api/chat \
     -H 'Content-Type: application/json' \
     -d '{
       "incident_id": "INC-402",
       "template": "sre-agent-v3",
       "prompt": "Re-run the ledger-pool-triage procedural skill on INC-402 and report the updated SKILL_REVISION findings."
     }' | jq '{actor_name, template, tool_steps: [(.tool_steps // [])[].name], skill_output: ([(.tool_steps // [])[] | (.result | fromjson? // {}) | select(.command == "sh") | .output | split("\n")[:-1]] | last // (.reply | split("\n")))}'
   ```
   期待される出力（`SKILL_REVISION=v2` — `pool/store.go` での Go カーソルリーク検出を追加）:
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
   **手順 3 と手順 4 の間で変化した点**（`skill_output`、`v1` 対 `v2`）:
   - `SKILL_REVISION` が `SKILL_REVISION=v1` -> `SKILL_REVISION=v2` に切り替わり、`CHECK_SCOPE` が `pool_config_baseline` -> `pool_config_and_cursor_leak` に拡張されました。
   - `skill_output` の末尾に 3 つの新しい診断行が出現しました: `CURSOR_LEAK_DETECTED=true`、`CURSOR_LEAK_LOCATION=pool/store.go:ReconcileTransfer`、および `CURSOR_LEAK_DETAIL=rows.ValidateChecksum() returns on checksum error before rows.Close() releases the pool slot`。
   - これらすべてが、コンテナイメージを再ビルドしたり `ActorTemplate/sre-agent-v3` に一切触れたりすることなく、レジュームされた `inc-402` Actor 上で実行されました。

   `sre-agent-v3` の **Golden Snapshot** タグがまったく変化していないことを確認します。
   ```bash
   SNAP_AFTER="$(kubectl ate get actor-template sre-agent-v3 -a "$ATESPACE" -o json | jq -r '.status.goldenSnapshotStatus.goldenTag.name')"
   [[ "$SNAP_BEFORE" == "$SNAP_AFTER" ]] && echo "Zero Golden Snapshot churn: $SNAP_AFTER"
   ```

## チェックポイント

モジュール 03 の状態を検証します。

```bash
make verify MODULE=3
```

**追いつく必要がありますか？** `make catch-up MODULE=4` を実行してください（`modules/03-skill-registry/solution/main.go` から `sre-agent-v3` を再ビルドする場合は `RESET=1` を追加してください）。

次へ: [Agent Registry によるディスカバリとゼロコンピュート修復ゲート](../04-agent-registry-mcp-a2a/README.md)
