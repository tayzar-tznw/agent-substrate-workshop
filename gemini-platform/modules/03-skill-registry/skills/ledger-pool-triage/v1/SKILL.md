---
name: ledger-pool-triage
description: ledger-api (config/pool.yaml) におけるコネクションプールのサイジングおよびアイドルタイムアウトの飽和リスクを診断します。
license: Apache-2.0
compatibility: POSIX sh inside /workspace/ledger-api
metadata:
  revision: v1
  service: ledger-api
allowed-tools: clone_repo read_workspace_file run_workspace_command
---

# Ledger Pool Triage ランブック (リビジョン v1)

Incident Actor サンドボックス内で以下の正確な手順に従い、`ledger-api` に対するベースラインのコネクションプール診断を実行してください。

1. `clone_repo`（`repo="ledger-api"`）を呼び出して、`ledger-api` リポジトリが `/workspace/ledger-api` にクローンされていることを確認します。
2. `run_workspace_command` を使用して、展開された Procedural Skill 診断スクリプトを実行します。
   - `command`: `"sh"`
   - `args`: `[".skills/ledger-pool-triage/scripts/diagnose_pool.sh"]`
   - `dir`: `"ledger-api"`
3. `SKILL_REVISION=v1` のキーバリュー出力および JSON 出力、特に `MAX_OPEN_CONNS`、`IDLE_TIMEOUT_SECONDS`、`ACQUIRE_TIMEOUT_MS`、`POOL_CONFIG_STATUS` を報告します。
