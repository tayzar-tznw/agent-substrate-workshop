# AGENTS.md

`GoogleCloudPlatform/agent-substrate-workshop` で作業する AI コーディングエージェント向けのコンテキストです。

## プロジェクト概要

Google Kubernetes Engine（GKE）上の **Agent Substrate（`v1.0.0`）** でステートフルな AI エージェントフリートを構築、運用、ガバナンスするためのハンズオンワークショップリポジトリです。

このリポジトリは、自己完結型の 2 つのワークショップで構成されています。
- **`intro/`**: *信頼できないコードをセキュアなランタイムで実行: Kubernetes 上の Agent Substrate*（Substrate の基礎、Actor ライフサイクル、ゴールデンスナップショット、サスペンド/レジューム、高密度集積・アイドル管理、および `intro/optional/` の 10 個の上級オプションラボ）。
- **`gemini-platform/`**: *GKE 上の Agent Substrate と Gemini platform によるエンタープライズ AI エージェント*（ADK Go v2 SRE トリアージエージェント、Actor 境界、Gemini Sessions、Gemini Memory Bank、Skill Registry、Agent Registry MCP & A2A、Agent Identity、Ingress `GCPAgentGateway`、Model Armor & Auth Manager 3LO、OpenTelemetry GenAI トレースとオンライン評価）。

## リポジトリ構成

```
.
├── intro/                 # Intro ワークショップ: Substrate の基礎
│   ├── app/               # スターター Go エージェント & ゲートウェイ
│   ├── modules/           # 8 つのコアモジュール (00-setup .. 07-wrap-up)
│   ├── optional/          # 10 個のワークショップ後オプションラボ (A-env .. J-credential-injection)
│   ├── codelabs/          # 統合版 Codelabs エディション (claat)
│   ├── qwiklabs/          # Google Skills / Qwiklabs エディション (GKE004 & GKE005)
│   ├── observability/     # ダッシュボードとモニタリングマニフェスト
│   ├── instructor/        # 進行手順書（ランブック）とトラブルシューティングガイド
│   ├── scripts/           # Makefile 自動化スクリプト & 検証テスト
│   ├── Makefile           # Intro ビルドおよびテストオーケストレーション
│   ├── AGENTS.md          # Intro エージェントガイドと同期コントラクト
│   └── README.md          # Intro カリキュラムのランディングページ
├── gemini-platform/       # Gemini platform ワークショップ: GKE 上のエンタープライズ AI エージェント
│   ├── app/               # ADK Go v2 SRE トリアージエージェント、ブローカー、シミュレーションバイナリ
│   ├── modules/           # 8 つのコアモジュール (00-setup .. 07-wrap-up)
│   ├── codelabs/          # 統合版 Codelabs エディション (claat)
│   ├── qwiklabs/          # Google Skills / Qwiklabs エディション (GKE006)
│   ├── docs/              # ADR (0001..0004) とアーキテクチャ仕様書
│   ├── instructor/        # 進行手順書（ランブック）とトラブルシューティングガイド
│   ├── scripts/           # Makefile 自動化スクリプト & 検証テスト
│   ├── Makefile           # Gemini platform ビルドおよびテストオーケストレーション
│   ├── AGENTS.md          # Gemini platform エージェントガイドと同期コントラクト
│   └── README.md          # Gemini platform カリキュラムのランディングページ
├── Makefile               # トップレベル委譲 (make test -> intro + gemini-platform)
├── renovate.json          # intro/app/go.mod と gemini-platform/app/go.mod の依存関係トラッキング
├── CONTRIBUTING.md        # オープンソース貢献ガイドライン
├── LICENSE                # Apache 2.0 ライセンス
├── README.md              # マルチワークショップのランディングページ
└── AGENTS.md              # トップレベルのメンテナーおよび AI エージェント向け指示書
```

## ブランディングと衛生（ハイジーン）ルール

- **プラットフォームのブランディング**: 常に **Gemini platform** を使用してください（廃止されたプラットフォーム名称は使用しないでください。DevSite で必要な場合は `keywords:` フロントマターに技術的な DevSite Nomenclature タグ `product:AgentPlatform` を維持してください）。
- **個人識別子**: ドキュメント、Makefile、マニフェスト、スクリプト内に個人の GKE クラスタ名、プロジェクト名、組織名、ノード名をハードコードしないでください。デフォルト値は `workshop.env`、`kubectl config current-context`、または `gcloud config get-value project` から導出してください。
- **公開用コンピュート用語**: 公開ドキュメント、マニフェスト、コメントでは内部的なコンピュート用語を使用しないでください（該当する場合は「compute obtainability」を使用してください）。

## マルチソース・ドキュメントの同期

両トラックのワークショップコンテンツは、次の 3 つの同期された形式で維持されています。

1. **モジュール式の信頼できる唯一の情報源（`NN-*/README.md`, `img/*.svg`）**:
   - モジュールタイトルには `# タイトル (NN min)` を使用し、サブセクションは `##` から開始し、図表の埋め込みには `../img/0N-*.svg` を使用します。
   - コアモジュールの末尾には `次へ: [...]` の相対リンクを置きます。
2. **DevSite Codelabs エディション（`codelabs/ja.md` + `codelabs/img/*.svg`）**:
   - `claat` YAML フロントマター（`language:GoLang`、`product:AgentPlatform`）で開始します。
   - 簡潔な `## はじめに`、それぞれの後に `Duration: MM:SS` が続く各コアモジュール、および `### 完了後` で終わる `## 付録: オプションコンテンツ` ステップを含みます。
   - 図表パスを `img/0N-*.svg` に書き換え、`次へ:` 行を省略し、リポジトリファイルへのリンクを完全な GitHub URL（`https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/<workshop>/...`）にし、シングルバッククォートのインラインコードスパン内に `<...>` 山括弧プレースホルダーを一切含めないようにします（`claat` はインライン `<code>` スパン内で `shouldEsc = false` を設定し、`<...>` を生の HTML タグとして除去してしまうためです）。
   - セルフペースのセットアップ（`modules/00-setup/README.md` および `codelabs/ja.md`）は、事前ウォームアップされたリソースがない新規の Google Cloud プロジェクトと Cloud Shell で動作する必要があります。`$(go env GOPATH)/bin`（`go install github.com/google/ko@...` の後）と `$PWD/bin` を `~/.bashrc` に永続化し、`gcloud beta container clusters create` の前に `container`、`monitoring`、`logging`、`cloudtrace` API を有効化し、`--disk-type pd-balanced --disk-size 100` を渡し、ノード間で均一な CPU プラットフォームを要求し（`e2-*` に対する警告を記載し、`C3_CPUS` クォータが利用できない場合の Ice Lake 固定 `n2-standard-4` / Skylake 固定 `n1-standard-4` フォールバックを明記する）、ポータブルな `sed`（`-i` なし）で `workshop.env.example` から `workshop.env` を作成して `gcloud container clusters get-credentials` を実行し、`kubectl ate` や `.workshop/` の検査コマンドより前の独立したコードブロックに `make install-status` を配置してください。
3. **Google Skills / Qwiklabs エディション（`qwiklabs/ja.md` + `qwiklabs/img/*.svg`）**:
   - YAML フロントマターを省略し（`# タイトル` から直接開始）、`Duration:` 行を省略し、`## 付録: オプションコンテンツ` およびオプションのオーバーレイへの参照・リンクをすべて省略します。
   - `CloudVLab/gcp-devrel-content` と同期されています:
     - **Intro ワークショップ**: `labs/gke005-agent-substrate-intro`（および `labs/gke004-kubecon-2026`）。`intro/scripts/test/qwiklabs_test.sh` で検証されます。
     - **Gemini platform ワークショップ**: `labs/gke006-agent-substrate-platform`。Terraform および `substrate-prewarm` Job で非 Substrate インフラを事前プロビジョニングし、`.prewarm/gemini-platform-prewarm.tar.gz` を展開し、`### クリーンアップ` を省略します。`gemini-platform/scripts/test/docs_sync_test.sh` で検証されます。

`modules/` 内の手順、コードブロック、SVG 図表を編集した場合は、必ず `codelabs/` と `qwiklabs/` にも同じ更新を適用してください。

## テストと品質保証

テストスイートは完全に分離されており、個別またはまとめて実行できます。

```bash
# 全ワークショップのテストを実行
make test

# Intro ワークショップのテストスイートを実行
make -C intro test

# Gemini platform ワークショップのテストスイートを実行
make -C gemini-platform test

# ワークショップアプリケーションに対して Go レースディテクタを実行
(cd intro/app && go test -race -count=1 ./...)
(cd gemini-platform/app && go test -race -count=1 ./...)
```
