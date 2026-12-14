---
title: "Controle do compilador"
description: "Macros usadas dentro de expressões para prometer um valor, esconder uma condição ou reescrever uma operação de bits."
order: 70
---

Estas macros são usadas dentro de expressões, como uma função que devolve um valor, e o ofuscador troca cada chamada durante o build. Sem ofuscar, os nomes valem `nil`, então adicione o bloco de atalhos de [Macros](/obfuscator/macros) quando o script também precisar rodar sem ofuscar.

| Macro | Assinatura | Para que serve |
|---|---|---|
| [AW_ASSUME](/obfuscator/macros/compiler-control/aw-assume) | `any AW_ASSUME(read: name \| indexed name, value: literal)` | Troca uma leitura pelo literal que você promete que ela vale; a leitura não fica no resultado. |
| [AW_OPAQUE](/obfuscator/macros/compiler-control/aw-opaque) | `boolean AW_OPAQUE(value: true \| false)` | Um `true` ou `false` calculado durante a execução, e o código não o mostra. |
| [AW_REWRITE](/obfuscator/macros/compiler-control/aw-rewrite) | `number AW_REWRITE(op: bit32 call, level: string literal)` | Um `bxor`, `band`, `bor` ou `bnot` calculado por uma mistura equivalente de operações. |
