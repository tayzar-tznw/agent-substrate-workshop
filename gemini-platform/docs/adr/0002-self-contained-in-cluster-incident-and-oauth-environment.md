# 2. クラスタ内で自己完結したインシデントおよび OAuth 2.0 環境（`prod-sim`）

ステータス: accepted

`00-setup` の間に、軽量かつ実際の Go ターゲットマイクロサービス（`ledger-api`）と、クラスタ内の Git・インシデントチケット・MCP・OAuth 2.0 サーバー（`ops-hub`）を Namespace `prod-sim` にデプロイし、すべてのワークショップモジュールが外部 SaaS アカウントのサインアップを必要とせず、実際のクラスタ状態に対して 100% ライブで動作するようにします。

## 背景と根拠

1. **Google Skills および BYO ラボでの外部 SaaS フリクションをゼロにする**: 一時的な Google Skills（Qwiklabs）クラスルームや新規の BYO Google Cloud プロジェクトの受講者は、90 分間のラボ中に企業向けの GitHub や Jira の OAuth 2.0 アプリケーションを作成できません。一方で、モジュール 05 では実際の **Agent Identity Auth Manager**（`gcloud agent-identity auth-providers` + `adk/v2/auth/gcp`）による 3-legged OAuth トークンブローカリングを実行する必要があります。Cloud の `gcloud agent-identity auth-providers` は `https://` の OAuth 認可およびトークンエンドポイント（`GITHUB_OAUTH_CLIENT_ID` または `AUTH_PROVIDER_HTTPS_URL`）を要求するため、`setup-governance.sh` は HTTPS OAuth エンドポイントが設定されている場合に Cloud `AuthProvider` を登録し、HTTP のみのクラスルームゲートウェイ（`localhost` port-forward や証明書なしのリージョナル LB IP）では、短寿命のサーバー側インメモリボールトストレージを備えた `ops-hub` 組み込みの標準準拠 OAuth 2.0 + S256 PKCE プロバイダーを自動的に使用します。
2. **モックのスナップショットではなく実際のステートフルなサンドボックスワークロード**: `ledger-api` は Cloud Logging に本物のエラーログを出力し、実際のコネクションプール/ゴルーチンの障害を発生させます。一方、`ops-hub` はベアの `ledger-api.git` リポジトリとインシデントチケット（`INC-402`: 通常のトリアージ、`INC-409`: 間接プロンプトインジェクションペイロード）を提供します。Incident Actor は `ledger-api.git` を `/workspace` にクローンし、gVisor 内で実際の診断スクリプトと `go test` を実行し、実際の git コミットをステージングして、承認された修復 PR を `ops-hub` へプッシュします。
