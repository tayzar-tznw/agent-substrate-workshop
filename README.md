# GKE 上の Agent Substrate ワークショップ

Google Kubernetes Engine（GKE）上の [Agent Substrate](https://github.com/agent-substrate/substrate)（`v1.0.0`）で、ステートフルな AI エージェントフリートを構築、運用、ガバナンスするためのハンズオンワークショップカリキュラムです。

このリポジトリには 2 つのワークショップが含まれています。

| ワークショップ | タイトル | 対象者と重点分野 | コードとガイド |
|---|---|---|---|
| **Intro** | [信頼できないコードをセキュアなランタイムで実行: Kubernetes 上の Agent Substrate](intro/README.md) | Substrate の基礎を学ぶプラットフォームエンジニア、Kubernetes オペレーター、AI インフラストラクチャ構築者向け。 | [`intro/`](intro/) |
| **Gemini platform** | [GKE 上の Agent Substrate と Gemini platform によるエンタープライズ AI エージェント](gemini-platform/README.md) | Actor 境界を越えてガバナンスされたステートフルな ADK エージェントを構築するエンタープライズ SRE、プラットフォームセキュリティ、AI エージェント開発者向け。 | [`gemini-platform/`](gemini-platform/) |

---

## ワークショップ一覧

### [Intro: 信頼できないコードをセキュアなランタイムで実行](intro/README.md)

素の GKE クラスタから始めて、Agent Substrate 上で独自の AI エージェントフリートを構築・運用します。8 つのコアモジュールを通じた約 85 分間の構成です:
- Agent Substrate をインストールし、`ateapi`、`atelet`、`router`、`egress` の役割を理解します。
- サンドボックス化された Go エージェントを Substrate の **Actor** として `gVisor` サンドボックス内で実行します。
- Cloud Storage のメモリスナップショットからのミリ秒単位のウォームリストアにより、ワーカーノード間で Actor をサスペンドおよびレジュームします。
- 常時稼働のゲートウェイを介してエージェントを Gemini に接続し、デフォルト拒否のエグレスポリシーを強制します。
- オーバーサブスクリプション、リクエストパーキング、アイドル自動サスペンドを使用して、20 個の同時実行エージェントを 2 台のワーカーノードに集積します。
- Prometheus、PromQL、Cloud Monitoring ダッシュボードでフリートのメトリクスとレイテンシを監視します。
- [`intro/optional/`](intro/optional/) にある 10 個のワークショップ後オプションラボ（`agent-substrate/env`、`google/ax`、カスタムアイドルトリガー、スナップショット分岐、ダイレクト gRPC クライアント、HPA、エージェントスウォーム、Kata/Cloud-Hypervisor マイクロ VM、認証情報インジェクション）でさらに深掘りします。

### [Gemini platform: GKE 上のエンタープライズ AI エージェント](gemini-platform/README.md)

GKE 上の **Agent Substrate（`v1.0.0`）** gVisor Actor 内で動作し、Actor 境界を越えて **Gemini platform** と統合された、ステートフルな **ADK Go v2**（`google.golang.org/adk/v2`）**プラットフォーム SRE トリアージエージェント**を構築、アップグレード、ガバナンス、トレース、評価します。8 つのモジュールを通じた約 95 分間の構成です:
- **Actor 境界**の強制: Google Cloud コンソール風の **Incident Console** を提供する常時稼働の **Governed Broker**（`sre-gateway`）のみを介して通信する、100% キーレスでデフォルト拒否の gVisor Incident Actor。
- **Gemini Sessions** によるゼロウェイク状態検査、および **Gemini Memory Bank** によるロールアウト間 / 兄弟 Actor 間の知識保持。
- SHA-256 検証済みの **Skill Registry** プロシージャルスキルバンドル（`v1` -> `v2`）による、再ビルド不要の動的ランタイム診断ツール配信。
- **Agent Registry** での A2A Agent Card 公開と MCP サーバーディスカバリ、およびオペレーターの承認が得られるまで Actor を Cloud Storage にサスペンド（`0 vCPU`）する ADK **Remediation Gate** での高影響度アクションの一時停止。
- 多層防御のゼロトラストガバナンス: GKE `Gateway` + `GCPAgentGateway` + `GCPAuthzPolicy`、Pod **Agent Identity** SPIFFE 認証情報、**Auth Manager** 3-legged OAuth（`S256` PKCE）、ライブ **Model Armor** プロンプトインジェクションブロック（`INC-409`）、および `0`-トークンのスナップショット衛生監査。
- 機密情報がマスクされた W3C **OpenTelemetry** GenAI スパンを **Cloud Trace** にエクスポートし、Pure Go の **Gemini platform** 自動評価器（`make eval`）でライブセッションを採点します。

---

## クイックスタート

各ワークショップは独自の設定、マニフェスト、ソリューション、テストを備えた自己完結型になっています。

```bash
# リポジトリをクローン
git clone https://github.com/GoogleCloudPlatform/agent-substrate-workshop
cd agent-substrate-workshop

# Intro ワークショップを進める場合
cd intro
cp workshop.env.example workshop.env
make preflight
make help

# または Gemini platform ワークショップを進める場合
cd ../gemini-platform
cp workshop.env.example workshop.env
make preflight
make help
```

---

## テストと品質保証

ルートディレクトリから、両方のワークショップのオフラインテストスイートを実行します。

```bash
# すべてのワークショップをテスト
make test

# 個別のワークショップをテスト
make test-intro
make test-gemini-platform
```

---

## マルチソース・ドキュメントの同期

両トラックのワークショップドキュメントは、次の 3 つの公開形式向けに保守・同期されています。
1. **モジュールガイド（`modules/`）**: ステップバイステップの手順、図表、ソリューションファイルを含む信頼できる唯一の情報源となる Markdown。
2. **DevSite Codelabs（`codelabs/ja.md`）**: ステップの所要時間とオプションの付録ラボを含む、単一ページの `claat` 互換 Codelab。
3. **Google Skills / Qwiklabs（`qwiklabs/ja.md`）**: `CloudVLab/gcp-devrel-content` に準拠した事前ウォームアップ済みラボガイド（Intro ワークショップは `labs/gke005-agent-substrate-intro`、Gemini platform ワークショップは `labs/gke006-agent-substrate-platform`）。

---

## ライセンスと免責事項

このプロジェクトは Apache License, Version 2.0 の下でライセンスされています。詳細については [LICENSE](LICENSE)、コントリビューションガイドラインについては [CONTRIBUTING.md](CONTRIBUTING.md) を参照してください。

このプロジェクトはデモンストレーションのみを目的としています。本番環境での使用を意図したものではありません。

本ワークショップにおける Google Cloud サービスの利用には、[Google Cloud 利用規約](https://cloud.google.com/terms) および [Google Cloud サービス固有の利用規約](https://cloud.google.com/terms/service-terms) が適用されます。

[Google Open Source Software Vulnerability Rewards Program](https://bughunters.google.com/open-source-security) の対象資格は、[Google Open Source Software Vulnerability Reward Program Rules](https://bughunters.google.com/about/rules/open-source/google-open-source-software-vulnerability-reward-program-rules) によって決定されます。
