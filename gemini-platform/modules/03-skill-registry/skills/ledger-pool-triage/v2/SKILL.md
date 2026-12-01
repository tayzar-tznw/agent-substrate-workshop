---
name: ledger-pool-triage
description: config/pool.yaml におけるコネクションプールのサイジングと、ledger-api の Go ソースファイル全体にわたる未クローズの行カーソルリーク (rows.Close) を診断します。
license: Apache-2.0
compatibility: POSIX sh inside /workspace/ledger-api
metadata:
  revision: v2
  service: ledger-api
allowed-tools: clone_repo read_workspace_file run_workspace_command
---

# Ledger Pool Triage ランブック (リビジョン v2)

Incident Actor サンドボックス内で以下の正確な手順に従い、`ledger-api` に対してコネクションプールのサイジングチェックと Go 行カーソルリーク解析の両方を実行してください。

1. `clone_repo`（`repo="ledger-api"`）を呼び出して、`ledger-api` リポジトリが `/workspace/ledger-api` にクローンされていることを確認します。
2. `run_workspace_command` を使用して、展開された Procedural Skill 診断スクリプトを実行します。
   - `command`: `"sh"`
   - `args`: `[".skills/ledger-pool-triage/scripts/diagnose_pool.sh"]`
   - `dir`: `"ledger-api"`
3. `config/pool.yaml`（`MAX_OPEN_CONNS`、`IDLE_TIMEOUT_SECONDS`）と Go ソースのカーソル解放チェック（`CURSOR_LEAK_DETECTED`、`CURSOR_LEAK_LOCATION`、および `ReconcileTransfer` 内の `rows.ValidateChecksum()` より前に `defer rows.Close()` が実行されるかどうか）の両方をカバーする `SKILL_REVISION=v2` の調査結果を報告します。
