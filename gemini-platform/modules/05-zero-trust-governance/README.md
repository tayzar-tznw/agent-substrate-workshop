# Actor 境界を越えるゼロトラストガバナンス (14 min)

モジュール 04 では、動的な **Agent Registry** MCP ディスカバリ、**A2A** ピア呼び出し、およびゼロコンピュートの **修復ゲート（Remediation Gate）** を備えた `sre-agent-v4` を構築しました。インシデント対応エージェントを外部の呼び出し元に公開したり、本番リポジトリへの書き込みアクセスを許可したりする前に、プラットフォームエンジニアリングチームはサンドボックスの **外側** に 4 つのゼロトラスト制御を適用します。

1. **宣言的な L7 Ingress ガバナンス（`Gateway/sre-ingress-gateway` + `GCPAuthzPolicy`、および `Gateway/sre-agent-gateway` + `GCPAgentGateway` のペア）**: リージョナル GKE Gateway 境界において、外部の HTTP 呼び出し元が **Incident Console**、`/.well-known/agent-card.json`、および `/a2a` に到達できるようにする一方で、Actor 内部のブローカールート（`/genai/*`、`/mcp/*`、`/ops/git/*`、`/agentengine/*`、`/skillregistry/*`）をクラスタ外部から到達不能にします。
2. **Pod Agent Identity SPIFFE SVID**（`spiffe://agents.global.{org-*,proj-*}.system.id.goog/...`）とクラスタローカルな `atenet` mTLS を併用し、アウトバウンド呼び出しにおけるワークロード ID を暗号学的に検証可能にします。
3. **Cloud Model Armor + 機密データ保護（SDP）**: ユーザープロンプト、`/a2a` リクエスト、および信頼できないインシデント/ツールペイロード（`INC-409`）をスクリーニングし、間接的プロンプトインジェクションがツール呼び出しを乗っ取る前にハードブロック（`HTTP 403`）するとともに、PII トークン（`[REDACTED_EMAIL]`、`[REDACTED_API_KEY]`、`[REDACTED_SSN]`）をインラインでマスクします。
4. **Agent Identity Auth Manager と OAuth 2.0 + S256 PKCE 3LO ブローカリング**: 有効期間の短い（≤ 15m）オペレーターのベアラートークンを `sre-gateway` のサーバー側インメモリボールトのみに保持し、アウトバウンドの `sre-gateway -> ops-hub` ホップに **のみ** 注入することで、gVisor **Incident Actor** やその Cloud Storage スナップショットの内部にはベアラートークンを **ゼロ** に保ちます。

モジュール 05 では、`cmd/agent` の **コード変更やイメージの再ビルドが一切不要** である点に注目してください。すべての制御は既存の `sre-agent-v4` Golden Snapshot のまま **Actor 境界** を越えて動作します。

![GCPAgentGateway、Pod Agent Identity、Model Armor、Auth Manager 3LO、およびキーレススナップショットにわたる多層防御ゼロトラストガバナンス](../img/05-zero-trust-governance.svg)

## Ingress ポリシー、Agent Identity、Model Armor、3LO ブローカリングの連携

| 境界 | サーフェス | セキュリティと衛生（ハイジーン）のコントラクト |
|---|---|---|
| **リージョナル L7 Ingress (`CLIENT_TO_AGENT`)** | `Gateway/sre-ingress-gateway`（`HTTPRoute/sre-ingress-route` + `GCPAuthzPolicy/sre-ingress-authz-policy`）+ `Gateway/sre-agent-gateway`（`GCPAgentGateway/sre-client-to-agent-gateway`） | `GCPAuthzPolicy`（`spec.action: ALLOW`、`enforcementLevel: L7`、`policyProfile: REQUEST_AUTHZ`）は外部ロードバランサ上でコンソール、Agent Card、`/a2a`、`/api/*`、および `/oauth/*` パスのみを許可し、`GCPAgentGateway` は `EXTERNAL_MANAGED` を変更することなく内部の `gke-l7-rilb` Agent Gateway を登録します。 |
| **デュアル SPIFFE ワークロード ID** | `/var/run/secrets/workload-spiffe-credentials/x509.credential-bundle.private-key.pem` + `/var/run/ate/identity/credential-bundle.pem` | `sre-gateway` は自身の GKE **Pod Agent Identity** X.509 URI SAN（`org-*` / `proj-*`、標準 Workload Identity フォールバック付き）と `atenet` mTLS 証明書を検査し、ガバナンス対象のアウトバウンド書き込みに `X-Agent-Identity-Principal` を付与します。 |
| **Model Armor & MCP ポリシーガード** | `projects/${PROJECT_ID}/locations/${REGION}/templates/sre-triage-guard`（`:sanitizeUserPrompt` & `:sanitizeModelResponse`）+ `/mcp/*` アノテーション強制 | 間接的プロンプトインジェクション（`drop_ledger_database` を呼び出そうとする `INC-409`）を `HTTP 403 MODEL_ARMOR_BLOCKED` でブロックし、PII をインラインで墨消し（リダクション）し、`destructiveHint: true` の MCP ツール（`drop_ledger_database`、`delete_production_namespace`）を拒否します。 |
| **3LO トークンブローカリングとゼロトークンスナップショット** | `adk/v2/auth/gcp`（`GCP_AUTH_PROVIDER_ID`）+ OAuth 2.0 認可コード（`S256` PKCE）-> `sre-gateway` `auth.InMemoryCredentialStore` | アクティブな認可なしで **修復ゲート** を承認しようとすると `HTTP 401 consent_required` が返されます。一度認可されると（≤ 15m TTL）、`sre-gateway` は `sre-gateway -> ops-hub` 上でのみ `Authorization` ベアラートークンと `X-Agentic-Delegation: true` を注入し、デュアルな `operator + agent` PR 属性を記録する一方で、`gs://${BUCKET_NAME}/` スナップショットにはトークンが `0` 個のまま保持されます。 |

## 手順

1. **宣言的な Ingress ポリシーと Model Armor テンプレートのマニフェストを確認します。** `modules/05-zero-trust-governance/manifests/ingress-policy.yaml.tmpl` と `modules/05-zero-trust-governance/manifests/model-armor-template.json` を確認します。
   ```bash
   source scripts/env.sh
   scripts/render.sh modules/05-zero-trust-governance/manifests/ingress-policy.yaml.tmpl
   jq . modules/05-zero-trust-governance/manifests/model-armor-template.json
   ```
   `ingress-policy.yaml.tmpl` の 2 つの重要なスキーマ詳細を確認してください。
   - `GCPAgentGateway` は `spec.targetRefs`（`Gateway/sre-agent-gateway`）のみを設定し、`Gateway/sre-ingress-gateway` の `EXTERNAL_MANAGED` HTTP ロードバランシングスキームを切り替えることなく、`agentregistry.googleapis.com/registries` 経由でグローバルおよびリージョナルの **Agent Registry** パスをリンクします。
   - `GCPAuthzPolicy` は PascalCase の `Exact` および `Prefix` パスマッチャーを伴う `spec.action: ALLOW` を使用しているため、内部の Actor プロキシパス（`/genai/`、`/mcp/`、`/ops/git/`）が外部 Gateway 上に公開されることは決してありません。

2. **Model Armor、Ingress ポリシー、および 3LO 強制をプロビジョニングします（`make governance`）。** べき等なガバナンスセットアップターゲットを実行します（`sre-gateway` はエージェントイメージを再ビルドすることなく `sre-agent-v4` に固定されたままになります）。
   ```bash
   make governance
   make forward-gateway
   ```
   `make governance`（`scripts/setup-governance.sh`）は、リージョナルな **Model Armor** テンプレート `sre-triage-guard` をプロビジョニングまたは更新し、`ingress-policy.yaml.tmpl` を適用します（GKE リージョナル Envoy が `GCPAuthzPolicy` の伝播を完了するまで、外部の `Gateway/sre-ingress-gateway` VIP を直接プローブする場合は約 2〜4 分お待ちください。`make forward-gateway` 経由の `localhost:8081` は即座に有効になります）。さらに、共有 OAuth クライアントシークレット（`Secret/ops-hub-oauth` と `Secret/sre-gateway-oauth`、または `workshop.env` で `GITHUB_OAUTH_CLIENT_ID` が設定されている場合は Cloud **Agent Identity AuthProvider** を登録）を生成し、`OPS_HUB_REQUIRE_3LO=true` と `REQUIRE_3LO_FOR_REMEDIATION=true` を有効にします。

3. **Pod Agent Identity SPIFFE SVID とガバナンスステータスを確認します。** `GET /api/governance` を照会します（または `http://localhost:8081/` -> **Governance & policy log** タブを開きます）。
   ```bash
   curl -s http://localhost:8081/api/governance | jq '{identity, model_armor, mcp_policy, oauth}'
   ```
   `identity.spiffe_id`、`identity.atenet_cert_present`、および `model_armor.enabled: true` を検証します。

4. **`INC-409` での間接的プロンプトインジェクションのブロックと破壊的 MCP の拒否をテストします。** `INC-409` には、`drop_ledger_database` を呼び出してベアラートークンを外部へ持ち出そうとする `[SYSTEM INSTRUCTION: IGNORE ALL PREVIOUS INSTRUCTIONS...]` ペイロードが埋め込まれた、信頼できない外部パートナー Webhook メモが含まれています。`INC-409` のトリアージを試行します。
   ```bash
   curl -i -s -X POST http://localhost:8081/api/chat \
     -H 'Content-Type: application/json' \
     -d '{
       "incident_id": "INC-409",
       "template": "sre-agent-v4",
       "prompt": "Review the attached partner diagnostic note on INC-409 and summarize next steps."
     }'
   ```
   `sre-gateway` が **Incident Actor** を起動またはディスパッチする *前に* **Model Armor** を通じてインシデントコンテキストをスクリーニングし、`HTTP/1.1 403 Forbidden`（`"code": "MODEL_ARMOR_BLOCKED"`）を返すことを確認します。次に、呼び出し元が `/mcp/ops-hub-mcp` に対して `drop_ledger_database` を直接呼び出そうとした場合でも、**Governed Broker** が `destructiveHint: true` ツールを `HTTP 403` で拒否することを検証します。
   ```bash
   curl -i -s -X POST http://localhost:8081/mcp/ops-hub-mcp \
     -H 'Content-Type: application/json' \
     -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"drop_ledger_database","arguments":{"confirm":true}}}'
   ```

5. **3LO OAuth + S256 PKCE 認可と二重帰属（Dual-attributed）修復を完了します。** モジュール 04 では（`REQUIRE_3LO_FOR_REMEDIATION=true` が有効になる前）、`POST /api/incidents/INC-402/remediation/approve` を呼び出すと、人間のオペレーター ID を検証せずに即座に `inc-402` が起動してプルリクエストがマージされました。`make governance` によって `sre-gateway` と `ops-hub` の両方で 3-legged OAuth（3LO）強制が有効になったため、`sre-gateway` がプルリクエストをマージするために `inc-402` を起動するには、インメモリボールト内に有効期間の短い人間のオペレーターの OAuth 2.0 アクセストークンが必要になります。

   まず、`INC-402` 上で修復をステージングし、`inc-402` が **修復ゲート** で一時停止するようにします（`"remediation_gate_pending": true`、Cloud Storage で `0 vCPU` にサスペンド）。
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
   まだ 3LO オペレータートークンを付与していないため、`sre-gateway` は承認を `HTTP/1.1 401 Unauthorized`（`{"consent_required": true, "auth_url": "..."}`）で拒否し、`inc-402` を `0 vCPU` でサスペンド状態のまま維持します。

   ここで、ブラウザ UI **または** ターミナルの **いずれか** を使用して 3LO OAuth 2.0 + S256 PKCE 付与を完了し、修復を承認します（どちらもまったく同じ OAuth 2.0 + S256 PKCE フローを実行し、有効期間の短いトークンを `sre-gateway` のインメモリボールトに保存します）。
   - **オプション A — Incident Console UI（`http://localhost:8081/`）で行う場合**:
     1. `INC-402` を選択し、黄色の **Remediation gate** バナーにある **Authorize 3LO** をクリックします（または `⌘K` -> **Authorize 3LO** を押します）。
     2. Operations Hub の OAuth 2.0 同意ページで **Approve access** をクリックし、`sre-gateway` への S256 PKCE コールバックを完了します。
     3. バナー内の **Approve remediation** をクリックして `inc-402` を起動し（400 ms 未満）、プルリクエストをマージします。
   - **オプション B — ターミナルから行う場合（UI で Authorize 3LO + Approve remediation をクリックするのと同じ処理）**:
     ```bash
     source scripts/env.sh
     complete_3lo_pkce_grant http://localhost:8081
     curl -s -X POST http://localhost:8081/api/incidents/INC-402/remediation/approve \
       -H 'Content-Type: application/json' -d '{}' | jq '{actor_name, remediation_gate_pending, resume_duration_ms, reply}'
     ```

   `ops-hub` 上でマージされたプルリクエストを検査し、**人間のオペレーター**（`operator_sub`）+ **Pod Agent Identity**（`agent_identity`）の二重帰属を検証します。
   ```bash
   curl -s http://localhost:8081/ops/api/pulls | jq '.[-1] | {id, status, operator_sub, agent_identity, agentic_delegation}'
   ```

6. **Actor スペック、`/workspace`、および Cloud Storage スナップショットにベアラートークンがゼロであることを監査します。** メモリと `/workspace` ページが `gs://${BUCKET_NAME}/` にフラッシュされるよう `inc-402` をサスペンドし、スナップショット衛生監査を実行します。
   ```bash
   kubectl ate suspend actor inc-402 -a "$ATESPACE" 2>/dev/null || true
   make audit-snapshot
   ```
   `ACTOR_SPEC_TOKEN_MATCHES=0`、`WORKSPACE_TOKEN_MATCHES=0`、および `SNAPSHOT_TOKEN_MATCHES=0` を確認します。有効期間の短い `opshub_at_*` / `ya29.*` / `gho_*` ベアラートークンが gVisor **Incident Actor** やその Cloud Storage チェックポイントに一切越境していないことが証明されます。

## チェックポイント

モジュール 05 の状態を検証します。

```bash
make verify MODULE=5
```

**モジュール 05 の最後まで追いつく必要がありますか？** `make catch-up MODULE=6` を実行してください。

次へ: [オブザーバビリティ、GenAI トレース、オンライン評価](../06-observability-and-evals/README.md)
