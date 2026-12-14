---
title: "Virtualização"
description: "Macros que escolhem, função por função, o que roda dentro da máquina virtual."
order: 40
---

Nos quatro presets o seu código roda dentro de uma máquina virtual (VM), o que é mais seguro, porém mais lento do que Luau puro. Estas macros escolhem, por função, o que tem de ficar na VM, o que sai dela e o que deixa de capturar variáveis de fora.

| Macro | Assinatura | Para quê |
|---|---|---|
| [AW_VIRTUALIZE](/obfuscator/macros/virtualization/aw-virtualize) | `function AW_VIRTUALIZE(f: function literal)` | A função tem de rodar na VM, ou o build falha. |
| [AW_NO_VIRTUALIZE](/obfuscator/macros/virtualization/aw-no-virtualize) | `function AW_NO_VIRTUALIZE(f: function literal)` | A função fica como Luau normal, fora da VM, para código quente. |
| [AW_NO_UPVALUES](/obfuscator/macros/virtualization/aw-no-upvalues) | `function AW_NO_UPVALUES(f: function literal)` | As constantes de fora são escritas dentro da função, que não captura nenhum local. |
