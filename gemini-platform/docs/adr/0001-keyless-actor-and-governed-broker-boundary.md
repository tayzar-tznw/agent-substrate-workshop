# 1. Governed Broker 境界をまたいでルーティングされるキーレスの ADK Go v2 Incident Actor

ステータス: accepted

私たちは、環境変数、マウントされたボリューム、および GCS の RAM/ワークスペーススナップショット内に**認証情報を一切持たない**状態で、**Agent Substrate（`v1.0.0`）** の gVisor **Incident Actor**（`ateworker-gvisor`）内部で **ADK Go v2**（`google.golang.org/adk/v2`）の **Platform SRE Triage Agent** を実行し、すべてのアウトバウンドのモデル、セッション、メモリ、スキル、MCP、SaaS、およびテレメトリ通信を Substrate `EgressPolicy` 経由で常時稼働の **Governed Broker**（`Deployment/sre-gateway`）へとルーティングします。

## 背景と根拠

1. **エージェントを Actor 内部で実行する理由**: 本番インシデントの調査では、`/workspace` へのリポジトリのクローン、実行時に取得した信頼できない診断スクリプトの実行、`go test` の実行、ターンをまたいだパッチのステージング、および人間による修復承認待ちの間の `0 vCPU` / `0 MB RAM` へのサスペンド（`400ms` 未満での GCS 復元）が必要になるためです。
2. **GKE ガバナンスを `WorkerPool` ではなく `sre-gateway` にアタッチする理由**: 多重化された `ateworker-gvisor` Pod は時間の経過とともに多数の Actor をホストし、ゲストサンドボックス内からの GKE メタデータサーバーへのアクセスを遮断し、`atunnel` → `atenet-egress` 経由で Actor のイグレスをトンネリングするため、`GCPAgentGateway` や `app-hub-gke-controller` の A2A `Deployment` 検出の直接の対象にはなりません。さらに、Actor 内部で OAuth/IAM トークンを取得すると、有効なベアラー トークンが共有の GCS RAM スナップショットに永続化されてしまいます。
3. **特注の RPC よりもリバースプロキシ型ブローカールートを採用する理由**: `app/cmd/agent` の内部では、参加者は `http://sre-gateway.${NAMESPACE}.svc.cluster.local:8080/{genai,agentengine,agentregistry,mcp,ops,otlp}` を指すイディオマティックなアップストリーム ADK Go v2 コード（`llmagent`、`session.Service` および `memory.Service`、`skilltoolset`、`agentregistry` + `mcptoolset`、`toolconfirmation`、`otlptracehttp`）を記述します。ADK Go v2 のアップストリーム `memory/vertexai` クライアントは Application Default Credentials を使って gRPC で `REGION-aiplatform.googleapis.com:443` に接続するため、`brokerclient` が `sre-gateway/agentengine/*` へのキーレス HTTP 経由で ADK Go v2 の `session.Service` および `memory.Service` インターフェースを実装し、サンドボックスをクラウド認証情報から完全に切り離しています。`sre-gateway` は Pod **Agent Identity** SPIFFE SVID を保持し、アウトバウンドホップで WIF または **Auth Manager** 3LO 認証情報を付与し、**Model Armor** でペイロードをスクリーニングし、サンドボックス外で **Agent Registry** MCP ポリシーを強制します。
