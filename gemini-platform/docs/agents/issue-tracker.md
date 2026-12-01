# Issue トラッカー: GitHub

このリポジトリの Issue および仕様は GitHub Issue（`GoogleCloudPlatform/agent-substrate-workshop`）として管理されています。すべての操作には `gh` CLI を使用してください。

## 規約

- **Issue を作成する**: `gh issue create --title "..." --body "..."`。複数行の本文にはヒアドキュメントを使用してください。
- **Issue を読み取る**: `gh issue view NUMBER --json number,title,body,labels,comments`。
- **Issue 一覧を取得する**: 適切な `--label` および `--state` フィルターを付けて、`gh issue list --state open --json number,title,body,labels,comments --jq '[.[] | {number, title, body, labels: [.labels[].name], comments: [.comments[].body]}]'` を実行します。
- **Issue を親 Issue のサブ Issue にする**: `gh issue create --parent PARENT ...`、または事後に `gh issue edit PARENT --add-sub-issue CHILD`（`gh` 2.94+）を使用します。古い `gh` の場合は `gh api --method POST repos/OWNER/REPO/issues/PARENT/sub_issues -F sub_issue_id=CHILD_DB_ID`（下記の **ブロッキング** と同様のデータベース ID）を使用します。サブ Issue が使えない場合は、子 Issue の本文先頭に `Part of #PARENT` を記載してください。
- **Issue にコメントする**: `gh issue comment NUMBER --body "..."`
- **ラベルを付与 / 削除する**: `gh issue edit NUMBER --add-label "..."` / `--remove-label "..."`
- **クローズする**: `gh issue close NUMBER --comment "..."`

リポジトリは `git remote -v` から推論してください。クローン内で実行する場合、`gh` はこれを自動的に行います。

## トリアージ対象としての Pull Request

**リクエスト対象としての PR: いいえ（no）。** _（このリポジトリが外部 PR を機能リクエストとして扱う場合は `yes` に設定してください。`/triage` がこのフラグを読み取ります。）_

`yes` に設定した場合、PR は `gh pr` 相当のコマンドを使用して Issue と同じラベルおよびステートで運用されます:

- **PR を読み取る**: `gh pr view NUMBER --comments`、差分については `gh pr diff NUMBER`。
- **トリアージ対象の外部 PR 一覧を取得する**: `gh api --paginate 'repos/{owner}/{repo}/pulls?state=open' --jq '.[] | select(.author_association | IN("OWNER","MEMBER","COLLABORATOR") | not) | {number, title, author: .user.login, author_association, labels: [.labels[].name]}'`。
- **コメント / ラベル / クローズ**: `gh pr comment`、`gh pr edit --add-label`/`--remove-label`、`gh pr close`。

GitHub は Issue と PR で 1 つの番号空間を共有しているため、単なる `#42` はどちらの可能性もあります。まず `gh pr view 42` で解決を試み、該当しない場合は `gh issue view 42` にフォールバックしてください。

## スキルが「Issue トラッカーに公開する」と指示する場合

GitHub Issue を作成してください。

## スキルが「関連するチケットを取得する」と指示する場合

上記の **Issue を読み取る** に従って読み取ってください。

## Wayfinding 操作

`/wayfinder` によって使用されます。**map** は単一の Issue であり、チケットとして**子（child）** Issue を持ちます。

- **Map**: `wayfinder:map` ラベルが付いた単一の Issue で、Notes / Decisions-so-far / Fog の本文を保持します。`gh issue create --label wayfinder:map`。
- **子チケット**: GitHub のサブ Issue として map にリンクされた Issue です（**Issue を親 Issue のサブ Issue にする** を参照）。サブ Issue が有効でない場合は、map 本文のタスクリストに子を追加し、子本文の先頭に `Part of #MAP` を記載してください。ラベル: `wayfinder:TYPE`（`research`/`prototype`/`grilling`/`task`）。チケットをクレームしたら、担当する開発者にアサインします。
- **ブロッキング**: GitHub の**ネイティブ Issue 依存関係**が正規かつ UI 上で可視な表現です。`gh api --method POST repos/OWNER/REPO/issues/CHILD/dependencies/blocked_by -F issue_id=BLOCKER_DB_ID` でエッジを追加します。ここで `BLOCKER_DB_ID` はブロッカーの数値の**データベース ID**（`#number` や `node_id` ではなく、`gh api repos/OWNER/REPO/issues/N --jq .id` で取得）です。GitHub は `issue_dependencies_summary.blocked_by`（オープンのブロッカーのみ、ライブゲート）を報告します。依存関係が利用できない場合は、子本文の先頭に `Blocked by: #N, #N` の行を記載する方法にフォールバックしてください。すべてのブロッカーがクローズされると、チケットのブロックが解除されます。
- **フロンティアクエリ**: map のオープンな子 Issue を一覧表示し（map のサブ Issue / タスクリストにスコープを限定して `gh issue list --state open`）、オープンなブロッカーがあるもの（`issue_dependencies_summary.blocked_by > 0`、または `Blocked by` 行にオープンな Issue があるもの）およびアサイン済みのものを除外します。map の順序で最初のものが選ばれます。
- **クレーム**: セッション最初の書き込みとして `gh issue edit N --add-assignee @me` を実行します。
- **解決**: `gh issue comment N --body "ANSWER"` を実行し、次に `gh issue close N` を実行して、その後 map の Decisions-so-far にコンテキストポインター（要点とリンク）を追記します。
