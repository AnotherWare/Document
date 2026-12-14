---
title: "暗号化された定数"
description: "特定の文字列、数値、バッファを平文の出力に残さないためのマクロです。"
order: 30
---

難読化ツールはスクリプトのすべての定数をすでに保護していますが、これらのマクロはリテラルを個別に明示して保護します。キーを指定する形式を使うと、実行時にしか存在しない値にリテラルを結び付けることもできます。難読化しない状態ではこれらの名前が存在しないため、スクリプトを難読化せずに実行する場合は、[マクロ](/obfuscator/macros) のshim ブロックを追加してください。

| マクロ | シグネチャ | 用途 |
|---|---|---|
| [AW_ENCSTR](/obfuscator/macros/encrypted-constants/aw-encstr) | `string AW_ENCSTR(text, [key, value])` | 暗号化して保存される文字列です。キーを指定する形式では、実行時に正しい値が渡されたときだけ復号されます。 |
| [AW_ENCNUM](/obfuscator/macros/encrypted-constants/aw-encnum) | `number AW_ENCNUM(n, [checks])` | 平文の出力に残らない数値です。チェックを指定する形式では、実行時のチェックがすべて一致したときだけ復号されます。 |
| [AW_ENCBUF](/obfuscator/macros/encrypted-constants/aw-encbuf) | `buffer AW_ENCBUF(text, [key, value])` | 暗号化された文字列のバイト列を持つ `buffer` です。 |
| [AW_ONCESTR](/obfuscator/macros/encrypted-constants/aw-oncestr) | `string AW_ONCESTR(text)` | トップレベルで一度だけ読み取られることがビルド時に保証される文字列です。`minimum` では使えません。 |
