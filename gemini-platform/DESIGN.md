# DESIGN.md — Google Cloud Console デザインシステム（`sre-gateway` UI）

`sre-gateway` が提供するワークショップ Web インターフェースの視覚、空間、タイポグラフィ、およびインタラクション仕様です。

独立したコンシューマー向けチャットアプリや、ぼかしのあるダークなグラスモーフィズムのステージダッシュボードとは異なり、このインターフェースは **Google Cloud Console**（**Cloud Design System** / Pantheon GM2 Light & Dark トークンおよび **Gemini Cloud Assist Investigations**）を直接のモデルとしています。ライトモードとダークモードのどちらでも、純正のファーストパーティ Google Cloud Console 運用ビューのような操作感を提供します。

---

## 1. コアビジュアル原則

1. **本格的な Cloud Console のクロムと情報密度**: `8px` の空間グリッド（`4px` ハーフステップ）、`13px / 20px` の標準本文密度、フラットなトーナルサーフェス、および `1px solid` のヘアライン区切り線による精密な設計を採用し、ぼかしのあるグラスモーフィズム、ネオングラデーション、過度に大きなマーケティングヒーローカードは使用しません。
2. **厳格なセンテンスケース（Sentence Case）**: すべての見出し、ナビゲーション項目、タブ、テーブル列ヘッダー、チップ、バッジ、ボタンラベルは **sentence case** を使用します（例: `Approve remediation`、`Session ledger`、`Skill & agent catalog`、`Suspended · 0 vCPU`）。最初の単語、固有名詞（`Google Cloud`、`GKE`、`Agent Substrate`、`Gemini`、`Model Armor`）、および頭字語（`MCP`、`A2A`、`SPIFFE`、`OTel`、`RAM`、`CPU`、`SHA-256`、`3LO`）のみ大文字にします。`Title Case` や `text-transform: uppercase` は使用しません。
3. **SVG アイコンのみを使用**: Pantheon / Google Symbols のジオメトリに準拠した鮮明な `18px`〜`20px` のインライン SVG アイコン（`check_circle`、`warning`、`error`、`refresh`、`play_arrow`、`pause_circle`、`shield`、`terminal`、`memory`、`account_tree`、`dark_mode`、`light_mode`）を使用します。UI クロムに絵文字アイコンは使用しません。
4. **レイアウトシフトゼロのライト & ダークテーマ切り替え**: デフォルトは **Cloud Console ライトモード**（`data-theme="light"`）とし、`48px` Console Platform Bar の右上にアイコンのみのセグメント化された月/太陽トグル（`aria-label` + ツールチップ、テキストラベルなし）を配置します。テーマを切り替えると CSS カラーカスタムプロパティ（`--cm-sys-color-*`）**のみ**が上書きされ、フォントサイズ、パディング、ボーダー、寸法、DOM レイアウトは一切変化しません。

---

## 2. カラートークン（Cloud Design System ライト & ダークコンテキスト）

すべてのコンポーネントルールは `--cm-sys-color-*` カスタムプロパティを参照する必要があり、16進カラーリテラルをハードコードしてはなりません。

| セマンティックロール | CSS カスタムプロパティ | ライトモード（デフォルト） | ダークモード（`[data-theme="dark"]`） | 用途 |
| :--- | :--- | :--- | :--- | :--- |
| **Canvas / Base Surface** | `--cm-sys-color-surface` | `#ffffff` | `#202124` | メインページキャンバス、主要詳細パネル、チャットストリーム背景 |
| **Page Backdrop / Neutral Container** | `--cm-sys-color-neutral-container` | `#f1f3f4` | `#2a2b2e` | セカンダリワークスペース、テーブルヘッダー、フィルターバー、コードブロックヘッダー |
| **Surface Elevation 1** | `--cm-sys-color-surface-elevation-1` | `#ffffff` | `#2a2b2e` | Console カード、リソーステーブル、ドッキングされた Cloud Assist パネル |
| **Surface Elevation 2** | `--cm-sys-color-surface-elevation-2` | `#ffffff` | `#303134` | 上部 `48px` Platform Bar、ドロップダウンメニュー、ポップオーバー |
| **Surface Elevation 3** | `--cm-sys-color-surface-elevation-3` | `#ffffff` | `#36373a` | モーダルダイアログ（`⌘K` オペレーターツール）、スライドオーバードロワー |
| **Primary Text** | `--cm-sys-color-on-surface` | `#202124` | `#e8eaed` | 見出し、主要本文、テーブル値 |
| **Secondary / Metadata Text** | `--cm-sys-color-on-surface-variant` | `#5f6368` | `#bdc1c6` | タイムスタンプ、ラベル、キャプション、セカンダリアイコン |
| **Primary Action** | `--cm-sys-color-primary` | `#1a73e8` | `#8ab4f8` | フラットプライマリボタン塗りつぶし、アクティブタブインジケーター、リンク |
| **On Primary** | `--cm-sys-color-on-primary` | `#ffffff` | `#202124` | `--cm-sys-color-primary` 上の前景色テキスト/アイコン |
| **Primary / Selection Container** | `--cm-sys-color-selection-container` | `#e8f0fe` | `#394457` | 選択中の左ナビゲーション項目、アクティブフィルターチップ、情報コールアウト |
| **On Selection Container** | `--cm-sys-color-on-selection-container` | `#1967d2` | `#8ab4f8` | `--cm-sys-color-selection-container` 上の前景色テキスト/アイコン |
| **Hairline Divider** | `--cm-sys-color-hairline` | `#dadce0` | `#3c4043` | `1px solid` セクション境界線、カード境界線、テーブル行セパレーター |
| **Interactive Outline** | `--cm-sys-color-outline` | `#80868b` | `#9aa0a6` | ストロークボタン、テキスト入力、コンポーザー境界線 |
| **Active Outline** | `--cm-sys-color-outline-active` | `#1a73e8` | `#8ab4f8` | `2px` フォーカスリング / アクティブ入力境界線 |
| **Status Success** | `--cm-sys-color-status-success` | `#188038` | `#81c995` | 正常ステータスアイコン、`Running` / `Verified` ピルアクセント |
| **Status Success Container** | `--cm-sys-color-status-success-container` | `#e6f4ea` | `#37493f` | 正常バナーおよびステータスバッジ背景 |
| **Status Warning** | `--cm-sys-color-status-warning` | `#e37400` | `#fdd663` | `Remediation gate` / `Parked` / 注意アイコンおよびアクセント |
| **Status Warning Container** | `--cm-sys-color-status-warning-container` | `#fef7e0` | `#554c33` | 修復承認バナーおよび警告バッジ背景 |
| **Status Error** | `--cm-sys-color-status-error` | `#d93025` | `#f28b82` | インシデントアラート、Model Armor ブロック、MCP `403` 拒否アイコン |
| **Status Error Container** | `--cm-sys-color-status-error-container` | `#fce8e6` | `#523a3b` | 重大アラートバナーおよびブロック済みポリシーカード背景 |

---

## 3. タイポグラフィスケール

UI/本文には **Roboto**、ログ、差分、リソース名、SPIFFE ID、SHA-256 ダイジェスト、トレーススパンには **Roboto Mono** を使用します（すべてのメトリクス、レイテンシ、カウンターには `font-variant-numeric: tabular-nums` を適用します）。

| トークン | ファミリー | サイズ / 行高 | ウェイト | 用途 |
| :--- | :--- | :--- | :--- | :--- |
| `title-large` | `Roboto, system-ui, sans-serif` | `20px / 28px` | `400` | Console Action Bar 内のページ `<h1>` |
| `title-medium` | `Roboto, system-ui, sans-serif` | `16px / 24px` | `500` | カード `<h2>` ヘッダー、Cloud Assist パネルヘッダー、モーダルタイトル |
| `label-medium` | `Roboto, system-ui, sans-serif` | `13px / 20px` | `500` | ボタン、タブ、左ナビゲーション項目、テーブル列ヘッダー |
| `label-small` | `Roboto, system-ui, sans-serif` | `12px / 16px` | `500` | ステータスピル、メタデータバッジ、チップラベル |
| `body-medium` | `Roboto, system-ui, sans-serif` | `13px / 20px` | `400` | 標準本文、エージェントメッセージ、テーブルセル、説明文 |
| `body-small` | `Roboto, system-ui, sans-serif` | `12px / 16px` | `400` | ヘルパーキャプション、タイムスタンプ、トレーススパンのサブタイトル |
| `code` | `'Roboto Mono', ui-monospace, monospace` | `12px / 20px` | `400` | ワークスペース差分、診断スクリプト標準出力、CLI スニペット、URN |

---

## 4. ジオメトリ、スペーシング & コンポーネント

- **スペーシンググリッド**: `4px`（`--space-50`）、`8px`（`--space-100`）、`12px`（`--space-150`）、`16px`（`--space-200`、デフォルトのカード内余白とグリッドガター）、`24px`（`--space-300`、ページパディング）。
- **角丸（Corner Radius）**:
  - `4px`（`--radius-xs`）: ボタン、入力欄、Console カード、コールアウトバナー、コードブロック、Cloud Assist プロンプトボックス。
  - `8px`（`--radius-sm`）: ポップオーバー、メニュー、モーダルダイアログ（`⌘K`）。
  - `9999px`（`--radius-full`）: ステータスチップ/バッジ（`Running`、`Suspended · 0 vCPU`、`Blocked by Model Armor`）、丸型アイコンボタン。
- **ボタン階層**:
  - **Flat Primary**（高さ `32px`、パディング `0 12px`、角丸 `4px`、`--cm-sys-color-primary` 塗りつぶし）: 1リージョンあたり最大**1つ**のプライマリ CTA（例: `Approve remediation`、`Send`）。
  - **Stroked Secondary**（高さ `32px`、`1px solid var(--cm-sys-color-outline)`）: セカンダリアクション（`Refresh`、`Inspect snapshot`、`Run online eval`）。
  - **Text Button**: 強調度の低いアクション（`Reject`、`Cancel`、`Clear`）。

---

## 5. Console シェル & パスベースルーティング

アプリケーションは、永続的な 3 ゾーンの **Google Cloud Console** シェル内でクリーンなパスベースルーティング（`?view=` クエリパラメータは不使用）を使用します。

1. **Global Console Platform Bar（`48px` 上部ヘッダー、`Elevation 2` + 下部ヘアライン）**:
   - 左側: 折りたたみ可能なナビゲーションメニューアイコン + Google Cloud 4色マーク + 製品タイトル `Gemini platform · Agent Substrate` + ストローク付きプロジェクトセレクターピル（`${PROJECT_ID}`）。
   - 右側: ライブ Broker SPIFFE ステータスインジケーター、控えめな `⌘K` Operator & Scenario Controls アイコンボタン、およびアイコンのみの **月 / 太陽テーマトグル**（`light_mode` / `dark_mode`）。
2. **折りたたみ可能な左セクションナビゲーション（展開時 `240px` / レール時 `56px`、右側 `1px` ヘアライン）**:
   - `/` — **Investigations**（Incident Console と Cloud Assist トリアージエージェント）
   - `/sessions` — **Session ledger & memory**（ゼロウェイクの **Gemini Sessions** イベントビューアーと **Gemini Memory Bank** の統合済みファクト）
   - `/catalog` — **Skill & agent catalog**（**Skill Registry** の SHA-256 リビジョン、**Agent Registry** の A2A Agent Card と MCP ツールポリシー）
   - `/about` — **Architecture**（コードベースのアーキテクチャと同期された、**Actor Boundary** のインタラクティブでアニメーション付きの Cloud Console スタイル SVG トポロジ図）
3. **プライマリ `/` 分割ワークスペース（Cloud Investigations + ドッキングされた Cloud Assist パネル）**:
   - **中央 Console 詳細キャンバス**:
     - 上部 **Action Bar**（`48px`）: インシデントセレクター（`INC-402` / `INC-409`）、Incident Actor 状態バッジ（`Running on worker-a`、`Suspended · 0 vCPU · <400ms wake`）、テンプレートバッジ（`sre-agent-v1..v4`）、および `Refresh` / `Suspend actor` ストロークコントロール。
     - 条件付き **Remediation Gate バナー**（`--cm-sys-color-status-warning-container`）: ADK の `toolconfirmation` がターンを一時停止して Actor を GCS にサスペンドした際に表示され、ステージングされたパッチの要約と `Approve remediation`（Flat Primary）および `Reject`（Text）ボタンを表示します。また、オペレーターの委任が必要な場合は 3LO **Auth Manager** 同意カードを表示します。
     - **Console 詳細タブ**: `Overview & workspace diff`（ライブ `/workspace/ledger-api` の git ステータスとステージングされたパッチ）、`Governance & policy log`（Model Armor の判定結果、MCP の `readOnlyHint`/`destructiveHint` チェック、キーレスのスナップショット検証）、および `Trace & online evals`（`gen_ai.*` ウォーターフォール + オートレータースコア）。
   - **右ドッキング SRE Triage Agent パネル（幅 `420px`、拡張可能、Gemini Cloud Assist をモデル化）**:
     - クリーンなヘッダー（`SRE triage agent` + セッション ID）、ツール/スキル呼び出し（`load_skill`、`run_workspace_command`、MCP クエリ）を段階的に折りたたみ表示するスクロール可能なターンストリーム、空のときのスターター調査チップ、および下部の `4px` 角丸プロンプトコンポーザー。
