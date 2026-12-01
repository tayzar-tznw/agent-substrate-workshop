# AGENTS.md

`GoogleCloudPlatform/agent-substrate-workshop/gemini-platform`（**GKE 上の Agent Substrate と Gemini platform によるエンタープライズ AI エージェント**）で作業する AI コーディングエージェント向けのコンテキストです。

## プロジェクト概要

`GoogleCloudPlatform/agent-substrate-workshop` のエンタープライズ AI エージェントワークショップです。参加者は、Google Kubernetes Engine（GKE）上の **Agent Substrate**（`v1.0.0`）gVisor Actor 内で動作し、Actor 境界を越えて **Gemini platform**（Model Garden、Gemini Sessions、Gemini Memory Bank、Skill Registry、Agent Registry MCP & A2A、Agent Identity、Ingress `GCPAgentGateway` + Model Armor & Auth Manager を備えた Governed Broker、および OpenTelemetry GenAI トレースとオンライン評価）と統合された、ステートフルな **ADK Go v2**（`google.golang.org/adk/v2`）**プラットフォーム SRE トリアージエージェント**を構築し、ガバナンスを適用します。

## ブランディングと衛生（ハイジーン）ルール

- 常に **Gemini platform** を使用してください（廃止されたプラットフォーム名称は使用しないでください。DevSite で必要な場合は `keywords:` フロントマターに技術的な DevSite Nomenclature タグ `product:AgentPlatform` を維持してください）。
- ドキュメント、Makefile、マニフェスト、スクリプト内に個人の GKE クラスタ名、プロジェクト名、組織名、ノード名をハードコードしないでください。デフォルト値は `workshop.env`、`kubectl config current-context`、または `gcloud config get-value project` から導出してください。
- 公開用の文章、マニフェスト、コメントでは内部専用のコンピュート用語を使用しないでください（該当する場合は「compute obtainability」を使用してください）。

## マルチソース・ドキュメントの同期

ワークショップコンテンツは **3 か所で同期して管理**されており、`make test` の実行中に `scripts/test/docs_sync_test.sh` によって自動的に強制検証されます。

1. **モジュール式の信頼できる唯一の情報源（`README.md`、`modules/00-setup/README.md`..`modules/07-wrap-up/README.md`、`modules/img/*.svg`）**:
   - モジュールタイトルには `# タイトル (NN min)` を使用し、サブセクションは `##` から開始し、図表の埋め込みには `../img/0N-*.svg` を使用します。
   - モジュール `00` から `06` の末尾には `次へ: [...]` の相対リンクを置きます。
2. **DevSite Codelabs エディション（[`codelabs/ja.md`](codelabs/ja.md) + `codelabs/img/*.svg`）**:
   - `claat` YAML フロントマター（`id: agent-substrate-gemini-platform`、`categories: GKE, Gemini platform, Agent Substrate`、`tags: GKE, Gemini, Agent Substrate, ADK`、`language:GoLang`、`product:AgentPlatform`）で開始します。
   - 簡潔な `## はじめに`（`Duration: 02:00`）、全 8 つのコアモジュール（`## セットアップ` から `## まとめと本番環境パターン` まで、各見出しの直後に `Duration: MM:SS` を置き、サブセクションを `###`/`####` に 1 レベル下げる）、および GKE Ambient Networking + Secure Web Proxy（`AGENT_TO_ANYWHERE`）エグレスオーバーレイを扱い `### 完了後` で終わる末尾の `## 付録: オプションコンテンツ`（`Duration: 10:00`）を含みます。
   - 図表パスを `img/0N-*.svg` に書き換え、`次へ:` 行を省略し、リポジトリファイルへのリンクを完全な GitHub URL（`https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/gemini-platform/...`）にし、シングルバッククォートのインラインコードスパン内に生の `<` 文字を一切含めず（`claat` は `<code>` 内で `shouldEsc = false` を設定するため）、トップレベル段落の `**...**` 内にインラインバッククォートを入れ子にしないようにします（`claat` がそれらを複数の `<p>` タグに分割してしまうため）。
3. **Google Skills / Qwiklabs エディション（[`qwiklabs/ja.md`](qwiklabs/ja.md) + `qwiklabs/img/*.svg`）**:
   - YAML フロントマターを省略し（`# GKE 上の Agent Substrate...` から直接開始）、`Duration:` 行を省略し、`## 付録: オプションコンテンツ` およびオプションのオーバーレイへの**すべての**参照・リンクを省略します。
   - `## セットアップ` では事前ウォームアップ済みの Google Skills `GKE006` 環境（Terraform が GKE `1.37` 上の `2× n1-standard-4` `Intel Skylake`、リージョナル Gateway、`ReasoningEngine`、`prod-sim`、および `.prewarm/gemini-platform-prewarm.tar.gz` を伴う `.workshop/` 状態を事前プロビジョニング）について説明し、`### クリーンアップ` を省略します。
   - すべての Apache-2.0 ヘッダー付き SVG（`modules/img/`、`codelabs/img/`、`qwiklabs/img/`）のバイト単位で同一のコピーを維持し、`@font-face` ブロックや外部 URL をゼロにします。

`modules/` 内の手順、コマンド、コードスニペット、または SVG 図表を編集した際は、必ず `codelabs/` と `qwiklabs/` にも該当する更新を適用してください。

## ガイド付きコード編集とテスト

- スターターの `app/cmd/agent/main.go` には `// WORKSHOP(module-1):` から `// WORKSHOP(module-4):` までのマーカーがあり、各 `modules/01..04/solution/main.go` は後続のすべての `// WORKSHOP(...)` マーカーを一字一句保持します（`scripts/test/solutions_test.sh`）。
- モジュール `01`〜`04` のすべてのガイド付きコード編集では、参加者に対して **`buildRunner` 関数全体**を置き換えるよう指示します（部分的なスニペットや手動の `import` ブロック編集は不可。`scripts/build.sh` が `sync_agent_imports` 経由でインポートを自動同期し、`.workshop/agent-image-features` を記録するため、`app/cmd/agent/main.go` が保存されていない場合 `scripts/render.sh` が高速に失敗します）。
- 既存のクラスタ上で `sre-gateway` の UI やブローカーの変更を再ビルドしてロールアウトするには（`make gateway` 単独では稼働中の `deploy/sre-gateway` イメージを再利用するため）、以下を実行します:
  ```bash
  make build-gateway
  make gateway
  make forward-gateway
  ```
- コミット前に必ず `make test`（`make test-go` + `lib_test.sh`、`preflight_test.sh`、`render_test.sh`、`solutions_test.sh`、`skill_publish_test.sh`、`governance_test.sh`、`observability_test.sh`、`hygiene_test.sh`、および `docs_sync_test.sh` を含む `make test-scripts`）を実行してください。

## エージェントスキル

### Issue トラッカー

このリポジトリの Issue と仕様は `gh` CLI 経由で管理される GitHub Issues（`GoogleCloudPlatform/agent-substrate-workshop`）にあります。`docs/agents/issue-tracker.md` を参照してください。

### トリアージラベル

5 つの正規トリアージラベル（`needs-triage`、`needs-info`、`ready-for-agent`、`ready-for-human`、`wontfix`）を使用します。`docs/agents/triage-labels.md` を参照してください。

### ドメインドキュメント

単一コンテキスト構成（リポジトリルートの `GLOSSARY.md`、`DESIGN.md` の UI 設計仕様、および `docs/adr/` の ADR）です。`docs/agents/domain.md` および `DESIGN.md` を参照してください。
