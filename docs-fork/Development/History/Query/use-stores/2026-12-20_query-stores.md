---
date: 2026-12-20T20:17
updated: 2026-12-20T20:17
completed: 2026-12-20T20:17
---

# useStores の型と保存列の対応

タグ `Active`、除外条件 `Not(Hidden)`、座標 `Position` をこの順に指定すると、`useStores(([position]) => …)` で座標を読めます。型上も保存列は1個です。

`1e8bcaaa` ではタグや除外した Trait が型上の列を消費し、推論された添字を使うと実行時に列が存在しないことがありました。`882501ad` で[上流の修正 #278](https://github.com/pmndrs/koota/pull/278)を取り込み、[StoresFromParameters](../../../../../packages/core/src/query/types.ts) を [getQueryStores](../../../../../packages/core/src/query/query-result.ts) に合わせました。`Or` の中のタグも除き、データのある Trait は指定順に残します。

[回帰テスト](../../../../../packages/core/tests/query-modifiers.test.ts)で、タグ、`Not`、データ Trait、タグ同士の `Or` を組み合わせた型と実際の値を確認しました。Node 24.4.0 と pnpm 10.32.0 で `node scripts/verify-fork.mjs` を実行し、型検査、ソース側278件、配布用247件、梱包が成功しました。neko に同梱した配布物でも、タグと `Not` を個別に使う場合と、両方を2列の前に置く場合の型、列順、読み書きを確認しました。

[History へ戻る](../../00_index.md)
