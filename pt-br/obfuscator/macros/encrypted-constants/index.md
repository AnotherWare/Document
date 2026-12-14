---
title: "Constantes cifradas"
description: "Macros que tiram do output em claro uma string, um número ou um buffer específico."
order: 30
---

O ofuscador já protege todas as constantes do script; estas macros marcam um literal de forma explícita, e as formas com chave o prendem a um valor que só existe em runtime. Sem ofuscar os nomes não existem, então adicione o bloco de shim de [Macros](/obfuscator/macros) quando o script também precisar rodar sem ofuscação.

| Macro | Assinatura | Finalidade |
|---|---|---|
| [AW_ENCSTR](/obfuscator/macros/encrypted-constants/aw-encstr) | `string AW_ENCSTR(text, [key, value])` | Uma string guardada cifrada; a forma com chave só a abre com o valor de runtime certo. |
| [AW_ENCNUM](/obfuscator/macros/encrypted-constants/aw-encnum) | `number AW_ENCNUM(n, [checks])` | Um número fora do output em claro; a forma com checagens só o abre quando as checagens de runtime batem. |
| [AW_ENCBUF](/obfuscator/macros/encrypted-constants/aw-encbuf) | `buffer AW_ENCBUF(text, [key, value])` | Um `buffer` com os bytes de uma string cifrada. |
| [AW_ONCESTR](/obfuscator/macros/encrypted-constants/aw-oncestr) | `string AW_ONCESTR(text)` | Uma string que o build garante ser lida uma vez só, no nível superior. Não vale no `minimum`. |
