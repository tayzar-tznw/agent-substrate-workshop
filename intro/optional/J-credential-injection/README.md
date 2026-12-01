# オプションラボ J — 下り（egress）認証情報インジェクション (60–90 min)

> **クラスタへの影響:** Namespace スコープ（`workshop` および `workshop-secrets`）に加え、`ate-system` の `k8s-credential-provider-namespace-policy` `ConfigMap` への 1 行のエントリ追加のみ。他のワークショップと並行して安全に実行できます。

**目標:** Actor に認証情報を一切保持させることなく、認証が必要な外部 API を呼び出せるようにします。
`HttpRuleEffects.replace_headers` を使用すると、一致する `https` ルールによってプレースホルダーのリクエストヘッダーを `ate-secret://PROVIDER_CLASS/PROVIDER_NAME/TAIL` 参照（`api/ateapi/v1/ateapi.proto`、`CredentialHeader`）から取得した値に置き換えることができます。この値は、小さな gRPC サービスである **credential provider**（`api/credprovider/v1/credprovider.proto`）をリクエスト時に呼び出すことで解決されます。

> **`SUBSTRATE_REF`（v1.0.0）の Substrate チェックアウトに対してファクトチェック済み:** Substrate には組み込みの `k8s.io` プロバイダー（`cmd/credential-provider/kubernetes-secrets`）が同梱されており、マニフェストは `manifests/egress-credential-injection/`、ガイドは `docs/egress-credential-injection.md` にあります。これは `ate-secret://k8s.io/default/NAMESPACE/SECRET/KEY` を Kubernetes Secret から解決し、デフォルトでは拒否（deny-by-default）します。どの Atespace がどの Namespace を読み取れるかは ConfigMap（`k8s-credential-provider-namespace-policy`）に一覧表示されます。`v0.4.0` 以降では、egress ゲートウェイは常に MITM TLS 終端（`egress-mitm.ate.dev` CA）を有効にして実行され、`ate-setup deploy` には `--credential-provider`（`{"name":"k8s.io"}`、`{"enabled":false}`、またはカスタムの `{"class":…,"endpoint":…}`）が必要です。このワークショップの `make install` は `--credential-provider='{"name":"k8s.io"}'` を渡すため、`k8s-credential-provider`、その `NetworkPolicy`、およびそれに接続された `atenet-egress` が最初からデプロイされます。

**前提条件:**
- `ko`、および任意の HTTPS API 用の API キー。手順では `https://httpbin.org` を使用します。これには実際のキーは不要で、受け取ったヘッダーをそのままエコーバックするため、注入されたヘッダーを確認できます。

1. `docs/egress-credential-injection.md`、`api/credprovider/v1/credprovider.proto`（単一 RPC のプラグインコントラクト）、`cmd/credential-provider/kubernetes-secrets` にある `k8s.io` プロバイダー、および `manifests/egress-credential-injection/` 内のマニフェストを読みます。
2. **credential provider が実行中であることを確認する。** `make install` が `--credential-provider='{"name":"k8s.io"}'` を渡しているため、`k8s-credential-provider` と `atenet-egress` はすでにデプロイされ接続されています。
   ```bash
   kubectl -n ate-system rollout status deploy/k8s-credential-provider
   kubectl -n ate-system get networkpolicy k8s-credential-provider
   kubectl -n ate-system logs deploy/atenet-egress --all-containers | grep 'egress credential injection enabled'
   make forward-router   # step 5 sends requests through localhost:8080
   ```
   *（`ATE_CREDENTIAL_PROVIDER='{"enabled":false}'` を指定してクラスタをインストールした場合は、今すぐ次のコマンドで `k8s.io` を有効化してください: `(cd .workshop/substrate && GOWORK=off go run ./cmd/ate-setup deploy atenet --credential-provider='{"name":"k8s.io"}') && make patch-router && make forward-router`。）*
3. `workshop-secrets` Namespace 内に `token` というキーを持つ `example-api` などの Secret に API キーを格納し、Atespace `workshop` に `workshop-secrets` の読み取りを許可するエントリを `k8s-credential-provider-namespace-policy` に追加します。プロバイダーは起動時にのみポリシーを読み込むため、その後に再起動してください。
   ```bash
   kubectl create namespace workshop-secrets
   kubectl -n workshop-secrets create secret generic example-api --from-literal=token=my-demo-token
   kubectl -n ate-system edit configmap k8s-credential-provider-namespace-policy
   # Under data.namespace-policy.yaml, replace `policies: []` with:
   #   policies:
   #   - atespace: workshop
   #     allowedNamespaces: [workshop-secrets]
   kubectl -n ate-system rollout restart deploy/k8s-credential-provider
   kubectl -n ate-system rollout status deploy/k8s-credential-provider
   ```
   （デフォルトの `ConfigMap` は、`data.namespace-policy.yaml` の下に `policies: []` とコメントアウトされた `team-a` / `ns1` の例が含まれています。`policies: []` を上記のブロックに置き換えてください。）
4. `egress-gateway.yaml` を拡張し、`effects.replaceHeaders` を持つ `https` ルールを追加して、`Authorization` ヘッダー（`prefix: "Bearer "`）を `ate-secret://k8s.io/default/workshop-secrets/example-api/token` からの認証情報で置き換えるようにします。`effects` は `https` ルール内の `hostnames` の隣に記述します。完成版は [`egress-fetch.yaml`](egress-fetch.yaml) にあります。
5. プレースホルダーの `Authorization: Bearer placeholder` ヘッダーを付けて API を呼び出す `/fetch` ルートを、エージェントのコピーに追加します（[`app/cmd/agent-fetch`](../../app/cmd/agent-fetch/main.go) が完成版です）。Actor はまた、egress ゲートウェイの MITM CA（`egress-mitm.ate.dev`）とパブリックルート CA（`system-roots.ate.dev`）の両方を信頼する必要があります。[`template.yaml.tmpl`](template.yaml.tmpl) は、`agent-v3` に `trustBundle.names: [egress-mitm.ate.dev, system-roots.ate.dev]` と `SSL_CERT_FILE` を備えた `systemInfo` ボリュームを追加したものです（両方について Substrate の `docs/egress-trust-bundle.md` で説明されています）。
   ```bash
   export FETCH_IMAGE="$(cd app && ko build --base-import-paths ./cmd/agent-fetch)"
   scripts/render.sh optional/J-credential-injection/template.yaml.tmpl | kubectl ate create actor-template -f -
   kubectl ate get actor-template agent-fetch-v1 -a workshop                 # repeat until GOLDEN TAG is set (~20s)
   kubectl ate create actor fetch1 --template=agent-fetch-v1 -a workshop
   scripts/egress.sh apply optional/J-credential-injection/egress-fetch.yaml --actor=fetch1
   curl -s -H 'ate-target-actor: workshop/fetch1' 'localhost:8080/fetch?url=https://httpbin.org/headers'
   curl -s -H 'ate-target-actor: workshop/fetch1' 'localhost:8080/fetch?url=https://example.com/'   # egress denied
   ```
   httpbin の応答には、エージェントのプレースホルダーを置き換えた `"Authorization": "Bearer my-demo-token"` が表示されます。次に、Actor の所有者が見ることができる場所のどこにもキーが存在しないことを確認します。`kubectl ate get actor-template agent-fetch-v1 -a workshop -o yaml`、`kubectl ate get actor fetch1 -a workshop -o yaml`、`scripts/egress.sh get --actor=fetch1`、および Logs Explorer 内の Actor のログにはすべて `ate-secret://` URI のみが含まれます。キーを目にしたのはプロバイダーと egress ゲートウェイだけです。（1 つ注意点があります: httpbin はヘッダーを**エコーバック**するため、この呼び出しの後はキーが Actor のメモリ内および次の `SNAPSHOT_FIDELITY_MEMORY` スナップショット内に残ります。実際の API は認証情報をエコーバックしません。）
6. ゲートウェイパターン（モジュール 4: ゲートウェイがモデル認証情報を保持し、Actor は外部を一切呼び出さない）と比較してください。プロバイダーによって認証が注入される Actor egress ルールを使うべきケースと、呼び出し全体を常時稼働（always-on）層にとどめるべきケースは、それぞれどのような場合でしょうか？

## クリーンアップ

```bash
kubectl ate delete actor fetch1 -a workshop
kubectl ate delete actor-template agent-fetch-v1 -a workshop
kubectl delete namespace workshop-secrets --ignore-not-found
```
