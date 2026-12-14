---
title: "コンパイル時の値"
description: "難読化ツールが値に置き換える名前です。スクリプトが難読化されているかどうか、ソースの行番号、エンジンのバージョンを扱います。"
order: 20
---

これらのマクロは引数を取りません。名前を書くと、ビルド時に難読化ツールが値に置き換えます。難読化しない状態では名前が `nil` になるため、スクリプトを難読化せずに実行する場合は、[マクロ](/obfuscator/macros) のshim ブロックを追加してください。

| マクロ | シグネチャ | 用途 |
|---|---|---|
| [AW_OBFUSCATED](/obfuscator/macros/compile-values/aw-obfuscated) | `boolean AW_OBFUSCATED` | ビルド時は `true` になります。`if AW_OBFUSCATED then` では有効な分岐だけが残ります。 |
| [AW_LINE](/obfuscator/macros/compile-values/aw-line) | `number AW_LINE` | 送信したファイル内で、この名前が書かれた行番号です。 |
| [AW_VERSION](/obfuscator/macros/compile-values/aw-version) | `number AW_VERSION` | エンジンのバージョンを 1 つの数値で表したものです(`0.1.0` は `100`)。 |
