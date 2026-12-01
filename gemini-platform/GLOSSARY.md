# GKE 上の Agent Substrate と Gemini platform によるエンタープライズ AI エージェント

プラットフォームエンジニアおよび AI エンジニアが、隔離されたサンドボックス内でステートフルなインシデント対応エージェントを構築し、マネージドなエンタープライズ向け状態管理、カタログ、セキュリティ、およびオブザーバビリティの各サービスでガバナンスを適用するためのハンズオンカリキュラムです。

## 用語集

### ランタイムとサンドボックス化

**Incident Actor**:
単一の本番インシデントの調査および修復パッチのステージングに特化した、ステートフルで隔離されたサンドボックスインスタンスです。ターン間でコンピュート消費ゼロ（`0 vCPU`）へサスペンドできます。
_避けるべき表現_: Agent pod、worker container、stateless replica

**Actor Boundary**:
認証情報を持たずスナップショット可能な Incident Actor と、常時稼働する ID・ポリシー・クラウドプラットフォームサービスとを隔てる信頼およびライフサイクル境界です。
_避けるべき表現_: Pod boundary、cluster perimeter

**Governed Broker**:
Actor Boundary の外側に位置する常時稼働のフロントドア兼アウトバウンドプロキシサービスです。暗号学的なエージェント ID を保持し、コンテンツをスクリーニングし、ツールポリシーを強制し、Incident Actor に代わって認証情報を付与します。
_避けるべき表現_: Sidecar、passthrough proxy、NAT gateway

**Golden Snapshot**（ゴールデンスナップショット）:
ウォーム状態になったテンプレートの共有ベースラインチェックポイントであり、すべての新しい Incident Actor は最初のターンでここから復元されます。
_避けるべき表現_: Base container image、cold boot state

### 状態管理、カタログ & ガバナンス

**Session Ledger**:
Incident Actor のターンイベントと状態デルタのクラウド管理された構造化レコードです。Incident Actor がサスペンド中でもクエリ可能であり、テンプレートのアップグレードをまたいで維持されます。
_避けるべき表現_: Snapshot log、local transcript

**Consolidated Memory**:
Session Ledger から非同期に抽出され、テンプレートのアップグレードやピア Incident Actor をまたいで呼び出される、蒸留された根本原因および運用ファクトです。
_避けるべき表現_: Raw chat history、filesystem snapshot

**Procedural Skill**:
指示書と決定論的な診断スクリプトをバンドルした、バージョン管理済みかつ SHA-256 検証済みの運用ランブックです。Incident Actor はテンプレートを再構築することなく、実行時にオンデマンドでこれを取得します。
_避けるべき表現_: Baked-in script、static prompt、container layer

**Remediation Gate**:
Incident Actor が状態を変更する運用アクションを実行する前に一時停止し、コンピュート消費ゼロへサスペンドする Human-in-the-Loop 承認チェックポイントです。
_避けるべき表現_: Synchronous sleep、polling loop

### インシデント環境とエクスペリエンス

**Target Service**:
シミュレーション Namespace 内で意図的に劣化させた状態で稼働している本番マイクロサービスです。Incident Actor はその障害症状、テレメトリ、およびソースコードを調査・修復します。
_避けるべき表現_: Mock app、fixture stub

**Operations Hub**:
自己完結型のソースリポジトリ、インシデントチケットトラッカー、修復ツールエンドポイント、および OAuth プロバイダーです。Incident Actor はこれに対してコードのクローン、チケットの読み取り、および人間が承認した修正の提出を行います。
_避けるべき表現_: Mock backend、external SaaS stub

**Incident Console**:
Governed Broker が公開する Google Cloud Console スタイルの Web インターフェースです。構造化された運用詳細ビューと、ドッキングされた会話型トリアージペインを組み合わせています。
_避けるべき表現_: Consumer chat app、marketing dashboard
