---
title: "Valores de compilação"
description: "Nomes que o ofuscador troca por um valor - se o script está ofuscado, a linha no código e a versão do motor."
order: 20
---

Estas macros não recebem argumentos: você escreve o nome e o ofuscador troca por um valor durante o build. Sem ofuscar, os nomes valem `nil`, então adicione o bloco de atalhos de [Macros](/obfuscator/macros) quando o script também precisar rodar sem ofuscar.

| Macro | Assinatura | Para que serve |
|---|---|---|
| [AW_OBFUSCATED](/obfuscator/macros/compile-values/aw-obfuscated) | `boolean AW_OBFUSCATED` | `true` no build; `if AW_OBFUSCATED then` mantém só o ramo que vale. |
| [AW_LINE](/obfuscator/macros/compile-values/aw-line) | `number AW_LINE` | A linha onde está escrita, no arquivo que você enviou. |
| [AW_VERSION](/obfuscator/macros/compile-values/aw-version) | `number AW_VERSION` | A versão do motor como um número (`0.1.0` é `100`). |
