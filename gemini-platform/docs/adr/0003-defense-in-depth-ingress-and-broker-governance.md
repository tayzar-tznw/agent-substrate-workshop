# 3. Ingress `GCPAgentGateway` とアウトバウンド `sre-gateway` を組み合わせた多層防御ガバナンス

ステータス: accepted

モジュール 05 では、2 つの相補的なレイヤーにわたってガバナンスを強制します。すなわち、`CLIENT_TO_AGENT` Ingress 境界上の宣言的な GKE **Agent Gateway** リソース（`networking.gke.io/v1` の `Gateway`、`GCPAgentGateway`、および `GCPAuthzPolicy`）と、それに対をなす `sre-gateway` のアウトバウンドブローカーパイプライン内部でのインライン **Model Armor**（`SanitizeUserPrompt` / `SanitizeModelResponse`）、**Agent Registry** MCP `readOnlyHint` / `destructiveHint` ポリシー評価、および **Agent Identity Auth Manager**（`adk/v2/auth/gcp`）による 3LO トークン注入です。

## 背景と根拠

1. **GKE `1.37+` リージョン全体での決定論的なクラスルーム動作**: 標準 L7 の `Gateway/sre-ingress-gateway`（`gke-l7-regional-external-managed`）と `GCPAuthzPolicy/sre-ingress-authz-policy`（パス数 `10` 以下、`LoadBalancingScheme: EXTERNAL_MANAGED`）は外部 HTTP `:80` トラフィックに対して即座にリコンサイルされます。一方、`GCPAgentGateway/sre-client-to-agent-gateway` は内部 `Gateway/sre-agent-gateway`（`gke-l7-rilb`）にアタッチされるため、`thetis` が `sre-ingress-gateway` の `AuthzPolicy` を `EXTERNAL_MANAGED` から切り替えてしまうことはありません。マネージドコントローラーによる `policyProfile: CONTENT_AUTHZ` や `operations[].mcp` の変換はリージョンごとのロールアウトフラグによって異なる場合があり、完全な `AGENT_TO_ANYWHERE` イグレスには GKE Ambient Networking + Secure Web Proxy（コールドセットアップに約 15〜20 分）が必要になります。
2. **実際のクラウド API と高速なセットアップ**: プロビジョニング済みの `ModelArmorTemplate` に対してライブの **Model Armor** API を呼び出し、`sre-gateway` 内部でライブの **Agent Registry** ツールアノテーションを評価することで、ラボのセットアップ時間を `10` 分未満に抑えつつ決定論的な HTTP `403` / プロンプトインジェクションブロック（`INC-409` および未承認の破壊的 MCP ツール）を保証し、Ambient Mesh + Secure Web Proxy は `07-wrap-up` のオプションオーバーレイとして位置づけています。
