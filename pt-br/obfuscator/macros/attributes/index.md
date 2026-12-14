---
title: "Atributos"
description: "Opções de ofuscação escritas no começo de um arquivo ou de uma função, dentro de AW_ATTRIBUTES."
order: 60
---

Atributos são opções de ofuscação escritas como primeiro statement de um arquivo ou de uma função, sempre dentro do contêiner `AW_ATTRIBUTES`. Um atributo mal usado é um erro de build que diz o atributo e a linha.

| Macro | Assinatura | Para que serve |
|---|---|---|
| [AW_ATTRIBUTES](/obfuscator/macros/attributes/aw-attributes) | `void AW_ATTRIBUTES(attribute: attribute call, ...)` | Agrupa os atributos de um arquivo ou de uma função. |
| [AW_VM](/obfuscator/macros/attributes/aw-vm) | `void AW_VM(mode: NONE \| DEFAULT \| STRONG)` | Escolhe a máquina virtual do arquivo. |
| [AW_PRESET](/obfuscator/macros/attributes/aw-preset) | `void AW_PRESET(level: FAST \| BALANCED \| SECURE)` | Dá ao arquivo a proteção de um preset do motor. |
| [AW_OPTIMIZE](/obfuscator/macros/attributes/aw-optimize) | `void AW_OPTIMIZE(level: integer)` | Aceita só o nível `1`, que é o que o motor já faz. |
| [AW_TRANSFORM](/obfuscator/macros/attributes/aw-transform) | `void AW_TRANSFORM(form: CONTROL_FLOW)` | Transforma o código de um arquivo gerado sem a VM. |
| [AW_INLINE](/obfuscator/macros/attributes/aw-inline) | `void AW_INLINE(enabled: true)` | Troca cada chamada de uma função pela expressão que ela retorna. |
| [AW_UNROLL](/obfuscator/macros/attributes/aw-unroll) | `void AW_UNROLL(enabled: true)` | Troca laços `for` numéricos curtos por cópias do corpo. |
| [AW_ERROR_HANDLING](/obfuscator/macros/attributes/aw-error-handling) | `void AW_ERROR_HANDLING(enabled: boolean)` | Escolhe se os erros trazem a linha do seu arquivo. |
