---
title: "コンパイラ制御"
description: "式の中で使い、値の保証、条件の隠蔽、ビット演算の書き換えを行うマクロです。"
order: 70
---

これらのマクロは、値を返す関数のように式の中で使います。難読化ツールがビルド時に各呼び出しを置き換えます。難読化しない状態では、これらの名前は `nil` になります。スクリプトを難読化なしでも実行したい場合は、[マクロ](/obfuscator/macros)にある shim ブロックを追加してください。

| マクロ | シグネチャ | 用途 |
|---|---|---|
| [AW_ASSUME](/obfuscator/macros/compiler-control/aw-assume) | `any AW_ASSUME(read: name \| indexed name, value: literal)` | 読み取りを、その値だと保証したリテラルに置き換えます。読み取りは出力に残りません。 |
| [AW_OPAQUE](/obfuscator/macros/compiler-control/aw-opaque) | `boolean AW_OPAQUE(value: true \| false)` | 実行時に計算される `true` または `false` です。コードを見ても値が分かりません。 |
| [AW_REWRITE](/obfuscator/macros/compiler-control/aw-rewrite) | `number AW_REWRITE(op: bit32 call, level: string literal)` | `bxor`、`band`、`bor`、`bnot` を、等価な演算の組み合わせで計算します。 |
