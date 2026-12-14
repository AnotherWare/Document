---
title: "LPH 互換性"
description: "難読化ツールが受け付ける LPH_ の名前、それぞれに対応する AW_ マクロ、および部分的にしか一致しない箇所を説明します。"
order: 10
---

`LPH_` で始まる名前は、Luraph 向けに書かれたスクリプトのために受け付けられます。それぞれ対応する `AW_*` マクロとして読み取られ、そのマクロのページの内容がすべて適用されます。新しく書くスクリプトでは `AW_*` の名前を使用してください。

## 名前の対応

| LPH の名前 | マクロ | 一致度 |
|---|---|---|
| `LPH_OBFUSCATED` | [AW_OBFUSCATED](/obfuscator/macros/compile-values/aw-obfuscated) | 完全。 |
| `LPH_LINE` | [AW_LINE](/obfuscator/macros/compile-values/aw-line) | 完全。 |
| `LPH_VERSION` | [AW_VERSION](/obfuscator/macros/compile-values/aw-version) | 部分的。数値はこのエンジンのバージョンなので、`LPH_VERSION >= 15` のような判定には、このエンジンの数値が渡されます。 |
| `LPH_ENCSTR`、`LPH_STRENC` | [AW_ENCSTR](/obfuscator/macros/encrypted-constants/aw-encstr) | 単純な形式は完全。キーを指定する場合、波括弧で囲んだキー `"{...}"` はエラーです。 |
| `LPH_ENCNUM`、`LPH_NUMENC` | [AW_ENCNUM](/obfuscator/macros/encrypted-constants/aw-encnum) | 完全(どちらの形式も)。 |
| `LPH_ENCBUF`、`LPH_BUFENC` | [AW_ENCBUF](/obfuscator/macros/encrypted-constants/aw-encbuf) | 単純な形式は完全。キーを指定する場合、波括弧で囲んだキーはエラーです。 |
| `LPH_ENCFUNC`、`LPH_FUNCENC` | [AW_ENCFUNC](/obfuscator/macros/encrypted-functions/aw-encfunc) | 部分的。関数内の文字列と数値を暗号化しますが、フローや名前は対象外です。キーが誤っていると、呼び出し時に `invalid` が発生します。 |
| `LPH_NO_VIRTUALIZE` | [AW_NO_VIRTUALIZE](/obfuscator/macros/virtualization/aw-no-virtualize) | 完全。関数は外側の変数を持たない、閉じた関数である必要があります。 |
| `LPH_JIT`、`LPH_JIT_MAX` | [AW_NO_VIRTUALIZE](/obfuscator/macros/virtualization/aw-no-virtualize) | 部分的。どちらも `LPH_NO_VIRTUALIZE` と同じ動作で、関数は VM の外の通常の Luau のまま残ります。強度の強弱による違いはありません。 |
| `LPH_NO_UPVALUES` | [AW_NO_UPVALUES](/obfuscator/macros/virtualization/aw-no-upvalues) | 部分的。定数である外側の変数はその値に置き換えられます。それ以外のキャプチャはエラーです。 |
| `LPH_ASSUME` | [AW_ASSUME](/obfuscator/macros/compiler-control/aw-assume) | 部分的。読み取りは指定した値に置き換えられ、その値はリテラルである必要があります。 |
| `LPH_OPAQUE` | [AW_OPAQUE](/obfuscator/macros/compiler-control/aw-opaque) | 完全。リテラルに置き換えられることはありません。 |
| `LPH_REWRITE` | [AW_REWRITE](/obfuscator/macros/compiler-control/aw-rewrite) | 部分的。`bit32` の `bxor`、`band`、`bor`、`bnot` のみが対象で、レベルは `"fast"`、`"standard"`、`"strong"` です。 |
| `LPH_ATTRIBUTES` | [AW_ATTRIBUTES](/obfuscator/macros/attributes/aw-attributes) | コンテナとしては完全。中の属性は `AW_*` で書く必要があります。 |

## 受け付けない形式

次の形式はビルドエラーになります。黙って無視されるものはありません。

- `AW_` プレフィックスのない属性。`LPH_ATTRIBUTES(VM(NONE))` ではなく `LPH_ATTRIBUTES(AW_VM(NONE))` と書いてください。メッセージは `VM não é um atributo conhecido de LPH_ATTRIBUTES (atributos: AW_VM, AW_PRESET, ...)` です。
- `VM(OPAL)` と `VM(ONYX)`。代わりに `AW_VM(DEFAULT)` と `AW_VM(STRONG)` を使用してください。
- `LPH_STACKALLOC` や `LPH_PRECHECK` など、その他の `LPH_*` の名前。メッセージは `LPH_STACKALLOC não é uma macro usada como chamada direta (regra: os prefixos AW_ e LPH_ são reservados; um nome seu precisa ser declarado ou atribuído no script)` です。
- まだ存在しない属性の形式。[AW_TRANSFORM](/obfuscator/macros/attributes/aw-transform) の `EXTRACT(GLOBALS)`、`EXTRACT(CONSTANTS)`、`REWRITE_NAMECALLS` です。
- `AW_OPTIMIZE(0)` と `AW_OPTIMIZE(2)`。存在するのはレベル 1 のみです。

## 難読化しない場合

スクリプトで `LPH_*` の名前を使っている場合は、shim ブロックでそれらの名前も定義する必要があります。必ずグローバルとして書き、`local` は使わないでください。詳しくは [マクロ](/obfuscator/macros) をご覧ください。

```luau
if not LPH_OBFUSCATED then
    LPH_ENCSTR = function(s) return s end
    LPH_NO_VIRTUALIZE = function(f) return f end
end
```

## 例

次の 2 行は同じ動作をします。

```luau
local f = LPH_NO_VIRTUALIZE(function(n) return n * 2 end)
local g = AW_NO_VIRTUALIZE(function(n) return n * 2 end)
```
