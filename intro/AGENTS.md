# AGENTS.md

このファイルは、`GoogleCloudPlatform/agent-substrate-workshop/intro`（**信頼できないコードをセキュアなランタイムで実行: Kubernetes 上の Agent Substrate**）で作業する AI コーディングエージェント（Antigravity など）向けのガイドラインを提供します。

## ワークショップコンテンツとマルチソース同期

ワークショップのドキュメントは **3 か所** で管理されており、コンテンツを変更する際は常にこれらを同期させる必要があります。

1. **信頼できる唯一の情報源（`modules/`、`optional/`、`README.md`）**:
   - [`README.md`](README.md): ルートのワークショップ概要、アジェンダ、前提条件、クイックスタート。
   - `modules/00-setup/README.md` から `modules/07-wrap-up/README.md`: 8 つのコアワークショップセクションの個別 README と、各モジュールの `manifests/` および `solution/`。
   - `optional/A-env/README.md` から `optional/J-credential-injection/README.md`: ワークショップ後の 10 個のオプションラボの個別 README とサポートファイル。
2. **Codelabs エディション（[`codelabs/ja.md`](codelabs/ja.md)）**:
   - Google Codelabs（`claat`）向けにフォーマットされた単一の統合 Markdown ファイル。`claat` YAML フロントマター、はじめに、順番に並んだ全 8 つのコアモジュール（`Duration: MM:SS` メタデータ付き）、および末尾の `## 付録: オプションコンテンツ` セクション内の全 10 個のオプションラボを含みます。
3. **Qwiklabs エディション（[`qwiklabs/ja.md`](qwiklabs/ja.md)）**:
   - 事前ウォームアップ済みの Qwiklabs ラボ（`CloudVLab/gcp-devrel-content` の `GKE004` / `GKE005`、`labs/gke004-kubecon-2026/` および `labs/gke005-agent-substrate-intro/`）に準拠した単一の統合 Markdown ファイル。「はじめに」と全 8 つのコアモジュールを含み、`claat` YAML フロントマター、`Duration: MM:SS` 行、末尾の `## 付録: オプションコンテンツ` セクション、オプションラボへの参照/リンク、および `### クリーンアップ` 削除コマンドを**含みません**（Qwiklabs は一時プロジェクトを自動的に削除するため）。

### ワークショップコンテンツ編集時のルール

ラボ内の手順、コマンド、説明、図表を追加、編集、または削除する場合は、以下の規約を維持しながら、**モジュール式ファイル（`modules/`、`optional/`、`README.md`）、[`codelabs/ja.md`](codelabs/ja.md)、および [`qwiklabs/ja.md`](qwiklabs/ja.md)**（コアモジュールおよびはじめにの変更時）のすべてに変更を適用してください。

- **フロントマター、セクション見出し、および `Duration` メタデータ**:
  - `modules/NN-*/README.md` では、タイトルを括弧書きの時間付き H1（例: `# セットアップ (10 min)`）とし、サブセクションは H2（`##`）から開始します。
  - [`codelabs/ja.md`](codelabs/ja.md) では、ファイルを `claat` YAML フロントマター（`--- id: ... ---`）で開始し、各コアモジュールを H2（`## セットアップ`）のトップレベルステップとして直後に `Duration: MM:SS`（例: `Duration: 10:00`）を置き、サブセクションは 1 レベル下げます（`###`、`####`）。
  - [`qwiklabs/ja.md`](qwiklabs/ja.md) では、YAML フロントマターを**省略**し（`# タイトル` から直接開始）、`##` 見出しの下の `Duration: MM:SS` 行を**省略**します（Qwiklabs は `claat` の期間指定行を解析せず、そのまま文字列として描画するため）。トップレベルセクションは引き続き H2（`## セットアップ`）を使用し、サブセクションは `###` / `####` にします。
  - [`codelabs/ja.md`](codelabs/ja.md) 内のすべてのオプションラボは、単一の Codelab ステップ（`## 付録: オプションコンテンツ`）内に配置します。付録内では、各オプションラボのタイトルを H3（`### オプションラボ A — ...`）とし、サブセクションは `optional/*-*/README.md` に比べて 2 レベル下げます（`####`、`#####`）。[`qwiklabs/ja.md`](qwiklabs/ja.md) ではこの付録自体を省略します。
- **画像参照とアセット**:
  - モジュール README では図表を `![...](../img/NN-*.svg)` として参照します（`modules/img/` に格納）。
  - [`codelabs/ja.md`](codelabs/ja.md) と [`qwiklabs/ja.md`](qwiklabs/ja.md) では図表を `![...](img/NN-*.svg)` として参照します（`codelabs/img/` と `qwiklabs/img/` に格納）。
  - `modules/img/` 内の画像を追加・変更した場合は、`codelabs/img/` と `qwiklabs/img/` 内のコピーも同様に更新してください。
- **リンク、ナビゲーション、および `claat` インラインコードの安全性**:
  - モジュール README の末尾には `次へ: [...]` ナビゲーション行がありますが、[`codelabs/ja.md`](codelabs/ja.md) と [`qwiklabs/ja.md`](qwiklabs/ja.md) のコアモジュールではこの `次へ:` 行を**省略**します（Codelabs と Qwiklabs は独自のステップナビゲーションを提供するため）。
  - [`codelabs/ja.md`](codelabs/ja.md) と [`qwiklabs/ja.md`](qwiklabs/ja.md) では、リポジトリファイルへのリンクに相対パスではなく、必ず完全な GitHub URL（`https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/intro/...`）を使用してください。公開された Codelab や Qwiklabs バンドル（`qwiklabs/en.md` と `qwiklabs/img/` のみ）にはリポジトリの残りのファイルが含まれないため、相対リンクが解決できないためです。これは付録にも適用されます（例: `optional/A-env/README.md` 内の `./patch-env-v060.py` は `https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/intro/optional/A-env/patch-env-v060.py` にします）。モジュールおよびオプションの README では相対リンクを維持します。
  - [`codelabs/ja.md`](codelabs/ja.md) の付録からコアモジュールへのリンクは、`../../modules/NN-*/README.md` ではなく、そのモジュールの Codelab ステップアンカーを使用します（`(#1)` セットアップから `(#8)` まとめまで）。
  - [`codelabs/ja.md`](codelabs/ja.md) 内のオプションラボへの相互参照は、`optional/*/README.md` への相対リンクではなく、Codelab ステップアンカー `(#9)`（`## 付録: オプションコンテンツ` のステップインデックス）を使用します。
  - [`qwiklabs/ja.md`](qwiklabs/ja.md) では、**オプションラボへのすべての参照とリンクを省略**してください（`(オプションラボ J)` や `(オプションラボ G を参照)` などの括弧書きの注記、`まとめ` 内の `### さらに進む: オプションラボ` サブセクション、`## 付録: オプションコンテンツ` ステップを含みます）。
  - **シングルバッククォートのインラインコードスパン内に `<...>` 山括弧プレースホルダーを一切含めない**: `claat` はインライン `<code>` スパン内で `shouldEsc = false` を設定するため、シングルバッククォート内の `<id>` や `<hash>` は生の HTML タグとして出力され、ブラウザによって消されてしまいます。`modules/`、`optional/`、`codelabs/en.md`、`qwiklabs/en.md` の全体で、山括弧なしの大文字プレースホルダー（例: `YOUR_TRACE_ID`、`TASK-tmpl-HASH`、`dev1`）を使用してください（`scripts/test/qwiklabs_test.sh` で強制されます）。
- **Codelabs / Qwiklabs 固有の意図的な差異**:
  - [`codelabs/ja.md`](codelabs/ja.md) と [`qwiklabs/ja.md`](qwiklabs/ja.md) における `## はじめに` は、[`README.md`](README.md) の凝縮版です（ステップナビゲーションと重複するアジェンダ表、クイックスタート、クリーンアップのセクションは省略します）。
  - **セルフペースのセットアップとアーキテクチャツアー（`modules/00-setup/README.md`、`modules/01-architecture/README.md`、`codelabs/en.md`）**: 事前ウォームアップされたリソースがない新規プロジェクトおよび Cloud Shell で最初から動作する必要があります — `$(go env GOPATH)/bin` と `$PWD/bin` を `PATH` と `~/.bashrc` に追加し、`gcloud beta container clusters create` の前に `container.googleapis.com`、`monitoring.googleapis.com`、`logging.googleapis.com`、`cloudtrace.googleapis.com` を有効化し、`--disk-type pd-balanced --disk-size 100` を渡し、均一な CPU プラットフォーム要件（Intel/AMD プラットフォームが混在してワーカー間の gVisor `MEMORY` スナップショット復元が壊れる `e2-*` に対する警告、および `C3_CPUS` クォータが利用できない場合の Ice Lake 固定 `n2-standard-4` / Skylake 固定 `n1-standard-4` フォールバック）を記載し、ポータブルな `sed`（`-i` なし）で `workshop.env.example` から `workshop.env` を生成して `kubectl` 認証情報を取得し、`周囲を確認する` 検査コマンドより前の独立したコードブロックに `make install-status` を配置してください。
  - [`qwiklabs/ja.md`](qwiklabs/ja.md) は事前ウォームアップ済みの `GKE004` / `GKE005` 環境（Module 0 / `ate-system` 境界）を反映しています: Terraform が `ate-cluster`（`2× n1-standard-4`）、GCS/AR/IAM、4 つのダッシュボードすべて、Agent Substrate（`v1.0.0`、パッチ済みルーター）をプロビジョニングし、全ノードに `ateworker-gvisor` を事前プルして、`.prewarm/workshop-prewarm.tar.gz`（`bin/{kubectl-ate,ko,egressctl}` + `.workshop/{worker-image,install-complete}`）をスナップショットバケットにステージングしつつ、`app/cmd/agent/main.go` には手を加えずに残します。
  - [`qwiklabs/ja.md`](qwiklabs/ja.md) では、`## セットアップ` で Qwiklabs 変数タグ（`<ql-variable key="project_0.project_id" placeHolder="PROJECT_ID"></ql-variable>` と `<ql-variable key="project_0.default_zone" placeHolder="ZONE"></ql-variable>`）および `<ql-code-block language="bash" templated noWrap>`（`{{{project_0.project_id | "PROJECT_ID"}}}`、`{{{project_0.default_region | "REGION"}}}`、`{{{project_0.default_zone | "ZONE"}}}`）を使用し、`.prewarm/workshop-prewarm.tar.gz` を展開し、`kubectl ate --help` を確認し、`make preflight` を実行し、`make verify MODULE=0`（フォールバックは `make catch-up MODULE=1`）を実行します。
  - [`qwiklabs/ja.md`](qwiklabs/ja.md) では、`## アーキテクチャツアー` は事前ウォームアップ済みの `ate-system` を検査し（`make install-status` を省略し、Terraform によるルーターパッチについて言及）、`## Hello Actor` から `## フリートのオブザーバビリティ` までは `modules/` および [`codelabs/ja.md`](codelabs/ja.md) と歩調を合わせたハンズオン形式を保ち、`## 高密度集積とアイドル管理` ではリファレンスクラスタのコスト（`2 台の c3-standard-4 ノード`）を明記し、`## まとめ` では `### クリーンアップ` を省略します。
  - [`codelabs/ja.md`](codelabs/ja.md) では、`## 付録: オプションコンテンツ` ステップの末尾に、まとめの「クリーンアップ」手順へ戻る Codelab 専用の `### 完了後` セクションを配置します。これは `optional/` には対応するファイルがないため、オプションラボを同期する際も付録の最後に維持してください。

### クロスリポジトリ同期コントラクト（`CloudVLab/gcp-devrel-content` `labs/gke004-kubecon-2026/` & `labs/gke005-agent-substrate-intro/`）

Qwiklabs（`labs/gke004-kubecon-2026/` および `labs/gke005-agent-substrate-intro/`）は、Terraform ブートストラップ（`tf/scripts/bootstrap-substrate.sh`）と Task 1 の両方でこのリポジトリの `WORKSHOP_REF`（デフォルトは `main`）をクローンするため、以下のファイルへの変更は稼働中の Qwiklabs ラボに影響し、`gcp-devrel-content` との調整が必要です。

| このリポジトリのファイル | `gcp-devrel-content/labs/gke004-kubecon-2026/` & `labs/gke005-agent-substrate-intro/` の対応先 |
|---|---|
| `workshop.env.example` (`SUBSTRATE_REF`, `BUCKET_NAME`, `AR_REPO`, `NAMESPACE`, `ATESPACE`) | `tf/substrate.tf`, `tf/main.tf`, `tf/scripts/bootstrap-substrate.sh` |
| `scripts/gcp-resources.sh` | `tf/main.tf`, `tf/gcp.tf` |
| `scripts/install-substrate.sh`, `scripts/patch-router.sh`, `scripts/dashboards.sh`, `observability/dashboard.json` | `tf/substrate.tf`, `tf/dashboards.tf`, `tf/dashboards/`, `tf/scripts/bootstrap-substrate.sh` |
| `app/cmd/egressctl` | `tf/scripts/bootstrap-substrate.sh`（`bin/egressctl` をビルドし、`bin/` + `.workshop/{worker-image,install-complete}` を `workshop-prewarm.tar.gz` にパック） |
| `qwiklabs/ja.md`, `qwiklabs/img/*.svg` | `instructions/en.md`, `instructions/img/*.svg`（Qwiklabs エディションでは `## Task N.` 見出し、フラグメント、`<ql-infobox>` を追加） |

---

## リポジトリ構造

| パス | 目的 |
|---|---|
| `modules/NN-*/` | コアワークショップセクション（`README.md`、`manifests/*.yaml.tmpl`、`solution/main.go`）。 |
| `optional/*-*/` | ワークショップ後オプションラボ（`README.md`、マニフェスト、アップストリームパッチスクリプト、`solution/main.go`）。 |
| `codelabs/` | 統合版 Codelabs Markdown（`ja.md`、オプションラボ付録を含む）と複製された図表アセット（`img/`）。 |
| `qwiklabs/` | 統合版 Qwiklabs Markdown（`ja.md`、コアモジュールのみ、オプションコンテンツ付録なし）と複製された図表アセット（`img/`）。 |
| `app/` | `cmd/agent`（参加者が編集）、`cmd/gateway`、`cmd/egressctl`、および `internal/` の共有パッケージを含む Go モジュール（`go.mod`）。 |
| `scripts/` | `Makefile` ターゲットを支える Bash & Python 自動化スクリプト（`lib.sh`、`render.sh`、`catch-up.sh`、`verify/NN.sh`、`test/*_test.sh`）。 |
| `observability/` | Cloud Monitoring `dashboard.json`、`podmonitoring.yaml`、Prometheus UI デプロイメント、サンプル PromQL クエリ。 |
| `instructor/` | インストラクター向け `runbook.md`（イベント準備、タイムスケジュール、カットライン）と `troubleshooting.md`。 |

---

## コード、ソリューション、およびマニフェストの規約

### ガイド付きコード編集（`WORKSHOP(...)` マーカー）
- 参加者はワークショップ中に [`app/cmd/agent/main.go`](app/cmd/agent/main.go) の `// WORKSHOP(module-2):`、`// WORKSHOP(module-3):`、`// WORKSHOP(module-4):`、および `// WORKSHOP(lab-c):` で示された箇所を編集します。
- 完成版のエージェントファイルは `modules/NN-*/solution/main.go` と `optional/*-*/solution/main.go` にあります。
- **マーカー保持ルール**: `make catch-up MODULE=<n>` はモジュールの `solution/main.go` を `app/cmd/agent/main.go` に上書きコピーします。そのため、すべての `modules/NN-*/solution/main.go` は、*後続の*すべてのモジュール（`> NN`）とすべてのオプションラボの `// WORKSHOP(...)` コメント行を一字一句そのまま保持し、かつ `app/cmd/agent/main.go` にコピーした際にクリーンにコンパイルできる**必要**があります。これは [`scripts/test/solutions_test.sh`](scripts/test/solutions_test.sh) によって検証されます。

### マニフェストテンプレート（`*.yaml.tmpl`）
- Kubernetes および Substrate のマニフェストテンプレートは拡張子 `.yaml.tmpl` を使用し、[`scripts/render.sh`](scripts/render.sh) を介してレンダリングされます。このスクリプトは `workshop.env` と `.workshop/` から環境変数（`PROJECT_ID`、`BUCKET_NAME`、`NAMESPACE`、`AGENT_IMAGE`、`WORKER_IMAGE` など）を置換します。
- テンプレート変数やマニフェスト構造を変更する場合は、[`scripts/render.sh`](scripts/render.sh)、[`scripts/catch-up.sh`](scripts/catch-up.sh)、および [`scripts/test/render_test.sh`](scripts/test/render_test.sh) を確認してください。

### キャッチアップおよび検証スクリプト
- 各コアモジュール `NN` には、`scripts/verify/NN.sh` の検証スクリプト（`make verify MODULE=N` で呼び出し）と、[`scripts/catch-up.sh`](scripts/catch-up.sh) 内のキャッチアップロジック（`make catch-up MODULE=N` で呼び出し）があります。
- モジュール内のリソース名、テンプレート名（`agent-v1`、`agent-v2`、`agent-v3`）、Actor 名（`hello`、`memo`、`buddy`、`swarm-01..20`）、またはポート番号を変更した場合は、それに合わせて `scripts/catch-up.sh` と `scripts/verify/NN.sh` も更新してください。

---

## テストと検証

Go コード、ソリューション、マニフェスト、ダッシュボード、またはシェルスクリプトを変更した後は、必ずオフラインテストスイートを実行してください。

```bash
make test
```

これにより以下が実行されます。
- `make test-go`: `app/` 内で `go vet ./...` と `go test ./...` を実行します。
- `make test-scripts`: `scripts/test/` 内のすべてのオフラインシェルおよび Python テストを実行します:
  - [`scripts/test/lib_test.sh`](scripts/test/lib_test.sh) — `scripts/lib.sh` 内のヘルパー関数のユニットテスト。
  - [`scripts/test/render_test.sh`](scripts/test/render_test.sh) — すべての `*.yaml.tmpl` マニフェストが未解決のプレースホルダーなしでクリーンにレンダリングされることを検証します。
  - [`scripts/test/dashboards_test.sh`](scripts/test/dashboards_test.sh) — ダッシュボード JSON ファイルと PromQL クラスタスコープを検証します。
  - [`scripts/test/solutions_test.sh`](scripts/test/solutions_test.sh) — `WORKSHOP(...)` マーカーを検証し、すべての `solution/main.go` を `app/` に対してコンパイルします。
  - [`scripts/test/preflight_test.sh`](scripts/test/preflight_test.sh) — クラスタのプリフライトチェックロジックをテストします。
  - [`scripts/test/delete_cluster_test.sh`](scripts/test/delete_cluster_test.sh) — クラスタと PVC のクリーンアップ動作をテストします。
  - [`scripts/test/qwiklabs_test.sh`](scripts/test/qwiklabs_test.sh) — `qwiklabs/ja.md` のフォーマット不変条件、図表同期、および `GKE004` 事前ウォーム契約を検証します。
