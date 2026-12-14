---
title: "Funções cifradas"
description: "Uma macro que cifra todas as strings e números de uma função atrás de uma chave."
order: 50
---

Uma macro sela todas as strings e números de uma função com uma chave de build; a função só roda quando uma chave de execução bate. `AW_ENCRYPT` é outro nome para a mesma macro.

| Macro | Assinatura | Para que serve |
|---|---|---|
| [AW_ENCFUNC](/obfuscator/macros/encrypted-functions/aw-encfunc) | `AW_ENCFUNC(f, key, rtKey)` | Cifra as constantes de `f`; uma `rtKey` errada faz a chamada dar o erro `invalid`. Alias: `AW_ENCRYPT`. |
