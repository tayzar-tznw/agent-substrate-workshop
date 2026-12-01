# オプションラボ D — タグ、クローン、リバート (20 分)

> **クラスタへの影響:** Namespace スコープ。`buddy` とそのクローンに対して操作を行います。ゲートウェイのアイドルサスペンドを一度オフ（`make idle-off`）にし、最後に再びオン（`make idle-on`）にします。

モジュール 4 以降の終了状態から開始します（先に進みすぎた場合は `make catch-up MODULE=5` で `agent-v3` 上の `buddy` Actor を用意できます）。

**tag**（タグ）は、Actor の外部スナップショットの独自のコピーを取得します。その後に Actor を再度サスペンドしたり削除したりしても、タグがコピーした内容には一切影響しません。タグから新しい Actor を作成したり（**clone**）、状態が分岐した Actor を自分自身の最後のスナップショットへ戻したり（**revert**）することができます。

> **Substrate ソースコードでの事実確認**（`SUBSTRATE_REF` 時点の `cmd/kubectl-ate/internal/cmd/tag.go`、`revert_actor.go`、`actor.go`）: `create tag` が受け取るのは `--actor` と `-a/--atespace` であり、スナップショットフィデリティではありません。ここでの `--scope` はテンプレートに設定する MEMORY/VOLUMES のスナップショットフィデリティではなく、*タグの*公開範囲（`atespace` または `published`）を意味します。また、`revert actor` には **`--tag` フラグが一切ありません**。クラッシュした Actor または実行中の Actor（あるいはノードローカルのスナップショットを持つ一時停止中の Actor）を、それ以降の実行だけを破棄して**自分自身の最後の外部スナップショット**へ戻します。なぜそちらの方が実は実用的なデモになるのかについては、下の「注目ポイント」を参照してください。

**まず、このラボのためにアイドルサスペンドをオフにします。** モジュール 5 のゲートウェイは 3 秒間アイドル状態が続いた Actor をサスペンドしますが、サスペンドは*新しいスナップショットの取得そのもの*です。つまり、`buddy` の「pineapple」スナップショットが `buddy` の最後の発言で上書きされ、さらに `revert` が拒否する `SUSPENDED` 状態になってしまいます。`make idle-off` は `IDLE_AFTER=0s` を設定して `localhost:8081` のゲートウェイポートフォワードを再起動します（ゲートウェイ Pod がロールします）。最後に `make idle-on` を実行して元に戻します。

```bash
make idle-off             # also (re)starts the gateway port-forward; never hand-roll `kubectl port-forward &`
curl -s localhost:8081/chat/buddy -d '{"message":"The secret word is pineapple."}' | jq .reply

# Suspend before tagging. An actor keeps exactly one external snapshot, replaced by its next suspend;
# only a tag survives that. (docs/api-guide.md: "To keep the snapshot a suspend just wrote, tag it with
# CreateTag while the actor is still suspended.")
kubectl ate suspend actor buddy -a workshop
kubectl ate create tag knows-pineapple --actor buddy -a workshop   # --scope defaults to "atespace"
kubectl ate get tags -a workshop

# Clone: a new actor that borrows buddy's tagged snapshot instead of agent-v3's golden snapshot.
kubectl ate create actor buddy-2 --template=agent-v3 --tag knows-pineapple -a workshop
make egress POLICY=modules/04-make-it-an-agent/manifests/egress-gateway.yaml ACTOR=buddy-2
curl -s localhost:8081/chat/buddy-2 -d '{"message":"What is the secret word?"}' | jq .reply   # pineapple

# Same past, same bootID: buddy-2 hasn't suspended yet (idle-suspend is off), so it's running the exact FULL
# snapshot buddy had when you tagged it (module 3's "restore process, same bootID" callout, module 5's
# "clones share a past" callout — this is the same mechanism, just via a tag instead of a golden snapshot).
curl -s localhost:8081/actors/buddy/state   | jq -r .bootID
curl -s localhost:8081/actors/buddy-2/state | jq -r .bootID    # same

# Diverge buddy, then revert it — not to the tag, to its OWN last snapshot (still "pineapple",
# since it hasn't been suspended again).
curl -s localhost:8081/chat/buddy -d '{"message":"Forget that. The secret word is now mango."}' | jq .reply
kubectl ate revert actor buddy -a workshop
curl -s localhost:8081/chat/buddy -d '{"message":"What is the secret word?"}' | jq .reply     # pineapple again
curl -s localhost:8081/actors/buddy/state | jq '{turns, bootID}'                              # turns rolled back; bootID matches buddy-2's

make idle-on              # restore Module 5's IDLE_AFTER=3s
```
アイドルサスペンドがオンの状態で上記の「分岐してからリバート」を動かすには、両方のコマンドが 3 秒以内に実行される必要があります。さもなければ、サスペンダーが先に「mango」をスナップショットしてしまうからです。これがこのラボの裏側にある教訓です。サスペンドを行うものはすべて Actor の唯一の外部スナップショットを置き換えてしまうため、古いスナップショットを保持できるのはタグだけです。

## 注目ポイント
- **タグのスコープとスナップショットフィデリティは別の設定項目です。** タグの `--scope atespace|published` は誰がそれを読めるか（同じ Atespace 内か、公開参照経由で任意の Atespace からか）を制御するものであり、MEMORY と VOLUMES のどちらにするかを選ぶものではありません。スナップショットフィデリティはテンプレート作成時に `snapshotConfig.preferredFidelity` で一度だけ設定します（`agent-v3` はモジュール 4 で設定した `SNAPSHOT_FIDELITY_MEMORY` を使用します）。
- **クローンは元の Actor と過去を共有します**（同じ `bootID`、同じ会話履歴）。これはモジュール 5 のゴールデンスナップショットの注記とまったく同じ仕組みですが、共有される時点がテンプレートのゴールデンスナップショットではなく、タグ付けした瞬間である点が異なります。Actor ごとに一意でなければならないもの（生成された ID、乱数シード、取得した認証情報）は、起動時ではなくクローン開始後の最初のリクエスト時に再生成する必要があります。
- **リバートは「このタグに戻る」ではありません。** ターゲットのスナップショットを引数に取ることはなく、クラッシュまたは実行中の Actor の現在の実行（あるいは一時停止中の Actor のノードローカルスナップショット）を破棄し、すでに持っている外部スナップショットを使って `SUSPENDED` 状態へ戻します。それでも、履歴の任意の時点ではなく「最後のサスペンド以降」をスコープとした本格的な「取り消し（undo）」として機能します。過去の任意の時点へ戻したい場合は、Actor を削除して代わりにタグから新しい Actor をクローンします — まさに上記のクローン手順で行ったとおりです。
- リバートは、**スナップショットのフィデリティに含まれるすべて**をロールバックします（`VOLUMES` フィデリティのテンプレートであれば `/data` も含まれます）。
- ユースケース: リスクのあるツール呼び出し前のチェックポイント、会話の分岐（クローン）、直前のターンやツール呼び出しに対する「undo」（リバート）、および準備済みの 1 つの状態から多数の Actor をウォームスタートさせる用途（大規模なクローン — オプションラボ H を参照）。

## クリーンアップ
```bash
kubectl ate delete actor buddy-2 -a workshop   # if it says "another operation is in progress", wait ~3s for idle-suspend to finish and retry
kubectl ate delete tag knows-pineapple -a workshop
```
（タグより先に Actor を削除してください — タグから作成された Actor は自身の最初のサスペンドまでそのスナップショットを借用しており、Substrate はまだそれを必要とするクローンが存在する状態でタグを削除する操作を阻止しません。）

## 次へ
他のオプションラボについて[モジュール 7 — まとめ](../../modules/07-wrap-up/README.md)に戻ってください。
