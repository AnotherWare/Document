---
title: "暗号化された関数"
description: "関数内のすべての文字列と数値をキーで暗号化するマクロです。"
order: 50
---

1 つのマクロで、関数内のすべての文字列と数値をビルドキーで封印します。関数は、実行時キーが一致したときにだけ動作します。`AW_ENCRYPT` は同じマクロの別名です。

| マクロ | シグネチャ | 用途 |
|---|---|---|
| [AW_ENCFUNC](/obfuscator/macros/encrypted-functions/aw-encfunc) | `AW_ENCFUNC(f, key, rtKey)` | `f` の定数を暗号化します。`rtKey` が一致しない場合、呼び出すと `invalid` エラーが発生します。別名: `AW_ENCRYPT`。 |
