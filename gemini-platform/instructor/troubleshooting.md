# トラブルシューティング

各項目には、**症状（Symptom）**、**根本原因（Cause）**、および実行可能な**対処法（Fix）**が記載されています。

遅れてしまった受講者は、`make catch-up MODULE=N` を実行することでモジュール `N-1` の検証済み終了状態へ冪等に収束させることができます。`app/cmd/agent/main.go` を保存する前に `ActorTemplate`（`sre-agent-v1..v4`）を作成してしまった場合は、`RESET=1` を追加してください（`make catch-up MODULE=N RESET=1`）。`RESET=1` は壊れたテンプレートとその Actor を削除し、該当モジュールの `solution/main.go` から `cmd/agent` を再ビルドして、クリーンなゴールデンスナップショットをウォーム状態にします。

## セットアップとプリフライト

| 症状 | 原因 | 対処法 |
|---|---|---|
| `make preflight` が `uniform-CPU node pools` で失敗する | クラスタが混合 CPU の `e2-*` ノード、またはピン留めされていない `n1-*` / `n2-*` プール（`AUTOMATIC` CPU プラットフォーム）を使用しています。Actor が Intel 上でチェックポイントを作成し AMD（または古いマイクロアーキテクチャ）上でウェイクすると、ワーカー間の `SNAPSHOT_FIDELITY_MEMORY` 復元が失敗します。 | 均一 CPU のノードプールをプロビジョニングしてください（`c3-standard-4`、`n4-standard-4`、明示的な `--min-cpu-platform` を指定した `n2-standard-4`、または Google Skills では `--min-cpu-platform="Intel Skylake"` を指定した `n1-standard-4`）。シングルノードまたは非本番のスモークテストに限り、`ALLOW_MIXED_CPU_FOR_TEST=true make preflight` で警告付きでゲートをバイパスできます。 |
| `error: unknown command "ate" for "kubectl"` | `bin/kubectl-ate` は `make install-bg` によってビルドされましたが、現在のシェルの `PATH` に `$PWD/bin` が含まれていません。 | リポジトリルートから `source scripts/env.sh`（または `export PATH="$PWD/bin:$PATH"`）を実行してください。 |
| JSON フィールド抽出時に `kubectl ate` が `-o` 出力フラグを拒否する | `kubectl-ate` `v1.0.0` は `-o table`、`-o json`、および `-o yaml` のみをサポートしています。 | `-o json` を `jq` にパイプしてください。例: `kubectl ate get actor inc-402 -a "$ATESPACE" -o json \| jq -r '.status.state'` |
| Artifact Registry へのプッシュ時に `ko build` が `403 Forbidden` で失敗する | `${REGION}-docker.pkg.dev` 用の Docker クレデンシャルヘルパーが設定されていないか、Artifact Registry の IAM がまだ伝播していません。 | `gcloud auth configure-docker "${REGION}-docker.pkg.dev" --quiet` を実行するか、`make gcp` を再実行してください。 |
| `make teardown ALL=1` 実行後に `make gcp` を再実行すると、ゴールデンスナップショットのアップロードが `Unavailable` で失敗する | `ate-api-server` は `ate-snapshot-transfer@${PROJECT_ID}.iam.gserviceaccount.com` 用の OAuth トークンをメモリ内に約 1 時間キャッシュします。このサービスアカウントを削除して再作成すると一意 ID が変わる一方で、`ate-api-server` は古いトークンソースを保持し続けます。 | API サーバーを再起動して、再作成されたサービスアカウントに対するトークンを発行させてください: `kubectl -n ate-system rollout restart deploy/ate-api-server && kubectl -n ate-system rollout status deploy/ate-api-server`。（`ate-system` が存在する場合、`scripts/gcp-resources.sh` がこれを自動化します。） |
| クライアント証明書が有効なワークステーション上で `make publish-skill` が `gcloud agent-registry` CLI 呼び出しで停止する | コンテキストアウェア mTLS が有効なワークステーションでは、`gcloud agent-registry` が `agentregistry.mtls.googleapis.com:443` に接続し、エンドポイントがクライアント証明書を拒否するとハングすることがあります。 | `scripts/publish-skill.sh` は REST および直接の `sre-gateway` バンドル同期へフォールバックする前に、`timeout 10` と `--http-timeout=8` で CLI プローブをラップしています。CLI プローブを待たずに `sre-gateway` へ直接同期するには、`SKIP_GCLOUD_SKILL_REGISTRY=1 make publish-skill REV=v2` を設定してください。 |

## Incident Actor とゴールデンスナップショット

| 症状 | 原因 | 対処法 |
|---|---|---|
| `ActorTemplate`（`sre-agent-v1..v4`）の `goldenTag` が一向に設定されない、またはゴールデン Actor が `CRASHED` になる | (1) `WorkerPool/sre-workers` の両方の Pod がすでに `RUNNING` 状態の Actor で埋まっているか、(2) `app/cmd/agent` 内のカスタム起動コードが `/readyz` が `200 OK` を返す前にアウトバウンド HTTP エンドポイントへ接続しようとしました。一時的なゴールデン Actor は、`EgressPolicy` を持つ Incident Actor にクローンされるまで `GoldenEgressPolicy=off`（厳格なゼロイグレス・デフォルト拒否）で実行されます。 | まず `kubectl ate get actors -a "$ATESPACE"` を確認し、実行中の Actor をサスペンド（`kubectl ate suspend actor inc-402 -a "$ATESPACE"`）してワーカースロットを空けてください。次に、コンテナ起動時の `/readyz` 前にネットワーク API を呼び出すのではなく、`agentruntime.Server` の遅延初回ターン初期化処理の内部に ADK ランナーと MCP 検出の初期化を配置してください。 |
| Incident Actor の状態が `CRASHED` である | エージェントプロセスが 0 以外の終了コードで終了したか、復元時のポート `80` `/readyz` ウェイクアッププローブに失敗しました。 | `kubectl ate logs actor inc-402 -a "$ATESPACE"` でログを確認してください。`kubectl ate revert actor inc-402 -a "$ATESPACE"` で直前の有効なスナップショットにロールバックするか、`kubectl ate delete actor inc-402 -a "$ATESPACE"` で削除して再作成してください。 |
| `app/cmd/agent/main.go` のコード変更が `inc-402` に反映されない | `ActorTemplate` のゴールデンスナップショットおよび `Actor` の `actorTemplate` 参照はイミュータブルです。イメージを再ビルドしただけでは、既存のテンプレートや実行中の Actor は変更されません。 | 次のモジュール用に `make catch-up MODULE=N RESET=1` を実行するか、新しいテンプレートリビジョンを登録し、`make gateway` 経由で `DEFAULT_ACTOR_TEMPLATE` を更新して、古い `inc-402` Actor を削除し、`sre-gateway` が新しいテンプレートから新しい Actor を作成するようにしてください。 |

## Governed Broker、ルーティング、およびゼロトラストガバナンス

| 症状 | 原因 | 対処法 |
|---|---|---|
| `atenet-router` への接続時に `sre-gateway` が `502` / mTLS `403` を返す | `atenet-router` の Envoy RBAC フィルターにまだ `spiffe://cluster.local/ns/workshop-301/sa/sre-gateway` が含まれていません（`make patch-router` なしで Substrate を手動インストールした場合や、Intro ワークショップと共有している場合によく発生します）。 | `make patch-router` を実行してください。`scripts/patch-router.sh` は Intro ワークショップの `workshop/gateway` エントリを削除することなく、`atenet-router` の既存の SPIFFE 許可リストに `spiffe://cluster.local/ns/${NAMESPACE}/sa/sre-gateway` を冪等にマージします。 |
| GKE `1.37` 上で Gemini、Model Armor、または Cloud Trace を呼び出す際に `sre-gateway` が `403 PermissionDenied` をログに出力する | Pod **Agent Identity** が有効なクラスタでは、アノテーション付き Pod からのアウトバウンド GCP API 呼び出しは `${PROJECT_ID}.svc.id.goog` に加えて `principal://agents.global.org-ORG_ID.system.id.goog/...` として認証されます。`make gcp` 後、IAM バインディングの伝播には 60〜90 秒かかる場合があります。 | `make gcp` を再実行し（Workload Identity プリンシパルと Pod **Agent Identity** プリンシパルの両方にロールをバインドします）、60 秒待機してください。プロジェクトのモデルクォータが枯渇している場合は、`MOCK_LLM=true make gateway` を実行して決定論的な応答で続行してください（`MOCK_LLM=false make gateway` で元に戻ります）。 |
| `POST /api/incidents/INC-402/remediation/approve` が `"consent_required": true` を伴う `HTTP 401` を返す | `make governance` によって `REQUIRE_3LO_FOR_REMEDIATION=true` が有効になった後は、修復のマージに `sre-gateway` のインメモリボールト内の短寿命（15 分以下）なオペレーター 3LO トークンが必要になります。設計上、`sre-gateway` または `ops-hub` をローリングするとインメモリの認可はクリアされます。 | **Incident Console**（`http://localhost:8081/`）で **Authorize 3LO** をクリックし、Operations Hub の同意画面でアクセスを承認するか、承認リクエストを再実行する前にターミナルで `source scripts/env.sh && complete_3lo_pkce_grant http://localhost:8081` を実行してください。 |
| Cloud Shell Web Preview でブラウザの 3LO 同意リダイレクトが `/api/oauth/callback` に到達できない | `PUBLIC_BASE_URL` が内部アドレスまたは停止した port-forward を指している状態で、ブラウザが Cloud Shell プロキシホスト名経由で Incident Console を開いています。 | `http://localhost:8081` にアクセスする際は `make forward-gateway` が実行中であることを確認するか、ヘッドレス PKCE ヘルパー（`source scripts/env.sh && complete_3lo_pkce_grant http://localhost:8081`）を実行してください。 |
| `POST /api/chat` が `HTTP 403`（`MODEL_ARMOR_BLOCKED`）を返す、または `/mcp/ops-hub-mcp` が `HTTP 403` を返す | モジュール 05 ステップ 4 で `INC-409`（間接プロンプトインジェクションペイロードが埋め込まれている）をトリアージした場合、または `destructiveHint: true` ツール（`drop_ledger_database`、`delete_production_namespace`）を呼び出した場合の想定通りの動作です。 | 通常のトリアージを行うにはインシデントセレクターを `INC-402` または `INC-403` に戻し、記録された判定結果を `GET /api/governance` または **Governance & policy log** タブで確認してください。 |
| `Gateway/sre-ingress-gateway` が `Programmed: False`（`reason: Invalid`）を報告する、または外部から `HTTP 500` を返す | `GCPAuthzPolicy/sre-ingress-authz-policy` のカスタマイズにより、ルール全体で合計 `10` 個を超えるパスマッチャーが追加され、Google Cloud Network Security `AuthzPolicy` の上限を超過しました。 | `modules/05-zero-trust-governance/manifests/ingress-policy.yaml.tmpl` 内の `paths` エントリ合計数を `10` 以下に保ち（`make test` が `scripts/test/governance_test.sh` 経由でこれを自動検証します）、`make governance` を再適用してください。 |
| `make gateway` または `make governance` の後に `curl http://localhost:8081/...` が `Connection refused` で失敗する | `Deployment/sre-gateway` をローリングすると、背後の Pod が置き換わり、ポート `8081` 上の既存の `kubectl port-forward` トンネルが終了します。 | `make forward-gateway` を実行して、古い port-forward プロセスをクリーンに置き換えてください。 |

## オブザーバビリティとオンライン評価

| 症状 | 原因 | 対処法 |
|---|---|---|
| `make observe` の直後、Cloud Monitoring の `sre_gateway_*` メトリクスチャートが空になっている | Managed Service for Prometheus は `15s` ごとに `PodMonitoring/sre-gateway` をスクレイプし、初期時系列データのインデックス作成に `1–2` 分かかります。 | チャットターンを 1 回送信（`INC-403`）してカウンターを増加させ、`curl -s http://localhost:8081/metrics \| grep '^sre_gateway_'` で即時の出力を確認したうえで、`90` 秒後に Cloud Monitoring を再読み込みしてください。 |
| GKE 上で `GET /api/traces/${TRACE_ID}` が `exported_to_cloud_trace: false` を報告する | Cloud Trace IAM（`roles/cloudtrace.agent` および `roles/serviceusage.serviceUsageConsumer`）がまだ伝播していないか、Service Usage Consumer 権限がない状態で明示的な `GOOGLE_CLOUD_QUOTA_PROJECT` ヘッダーが設定されています。 | `make gcp` を再実行し、`GET /metrics` で `sre_gateway_otel_export_errors_total` を確認し、Workload Identity および Pod **Agent Identity** デプロイメントでは `GOOGLE_CLOUD_QUOTA_PROJECT` を未設定のままにしてクォータが直接 `projects/${PROJECT_ID}` に課金されるようにしてください。 |
| モジュール 05 の手順を実行する前に `make eval` が接続に失敗する、またはスコアが `0.80` を下回る | `sre-gateway` に `:8081` で到達できない（ただし `make eval` は空きローカルポートで一時的なフォールバックトンネルを開きます）か、現在のセッションでモジュール 03（`REV=v2`）、モジュール 04（`INC-402` 修復）、およびモジュール 05（`INC-409` Model Armor ブロック）のフローがまだ実行されていません。 | `make catch-up MODULE=7` を実行し（欠落しているスキル、修復、ガバナンス、または兄弟メモリのマイルストーンを冪等に再生します）、`make eval` を再実行してください。 |
