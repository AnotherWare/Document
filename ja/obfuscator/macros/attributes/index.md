---
title: "属性"
description: "ファイルや関数の先頭に AW_ATTRIBUTES の中へ書く難読化オプションです。"
order: 60
---

属性は、ファイルまたは関数の最初の文として、必ず `AW_ATTRIBUTES` コンテナの中に書く難読化オプションです。属性の使い方を誤ると、属性名と行番号を示すビルドエラーになります。

| マクロ | シグネチャ | 用途 |
|---|---|---|
| [AW_ATTRIBUTES](/obfuscator/macros/attributes/aw-attributes) | `void AW_ATTRIBUTES(attribute: attribute call, ...)` | 1 つのファイルまたは関数の属性をまとめます。 |
| [AW_VM](/obfuscator/macros/attributes/aw-vm) | `void AW_VM(mode: NONE \| DEFAULT \| STRONG)` | ファイルで使う仮想マシンを選びます。 |
| [AW_PRESET](/obfuscator/macros/attributes/aw-preset) | `void AW_PRESET(level: FAST \| BALANCED \| SECURE)` | エンジンのプリセット 1 つ分の保護をファイルに適用します。 |
| [AW_OPTIMIZE](/obfuscator/macros/attributes/aw-optimize) | `void AW_OPTIMIZE(level: integer)` | レベル `1` のみ受け付けます。これはエンジンがすでに行っている処理です。 |
| [AW_TRANSFORM](/obfuscator/macros/attributes/aw-transform) | `void AW_TRANSFORM(form: CONTROL_FLOW)` | VM なしでビルドするファイルのコードを変換します。 |
| [AW_INLINE](/obfuscator/macros/attributes/aw-inline) | `void AW_INLINE(enabled: true)` | 関数の各呼び出しを、その関数が返す式に置き換えます。 |
| [AW_UNROLL](/obfuscator/macros/attributes/aw-unroll) | `void AW_UNROLL(enabled: true)` | 短い数値 `for` ループを本体のコピーに置き換えます。 |
| [AW_ERROR_HANDLING](/obfuscator/macros/attributes/aw-error-handling) | `void AW_ERROR_HANDLING(enabled: boolean)` | エラーにご自身のファイルの行番号を含めるかどうかを選びます。 |
