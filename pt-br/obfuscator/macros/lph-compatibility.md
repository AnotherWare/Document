---
title: "Compatibilidade com LPH"
description: "Quais nomes LPH_ o ofuscador aceita, a qual macro AW_ cada um corresponde e onde a equivalência é parcial."
order: 10
---

Os nomes que começam com `LPH_` são aceitos para scripts escritos para o Luraph. Cada um é lido como a macro `AW_*` equivalente, e tudo o que está na página dessa macro vale para ele. Em scripts novos, use os nomes `AW_*`.

## Nomes

| Nome LPH | Macro | Equivalência |
|---|---|---|
| `LPH_OBFUSCATED` | [AW_OBFUSCATED](/obfuscator/macros/compile-values/aw-obfuscated) | Total. |
| `LPH_LINE` | [AW_LINE](/obfuscator/macros/compile-values/aw-line) | Total. |
| `LPH_VERSION` | [AW_VERSION](/obfuscator/macros/compile-values/aw-version) | Parcial. O número é o da versão deste motor, então um teste como `LPH_VERSION >= 15` recebe o número deste motor. |
| `LPH_ENCSTR`, `LPH_STRENC` | [AW_ENCSTR](/obfuscator/macros/encrypted-constants/aw-encstr) | Total na forma simples. Com chave, a chave entre chaves `"{...}"` dá erro. |
| `LPH_ENCNUM`, `LPH_NUMENC` | [AW_ENCNUM](/obfuscator/macros/encrypted-constants/aw-encnum) | Total, nas duas formas. |
| `LPH_ENCBUF`, `LPH_BUFENC` | [AW_ENCBUF](/obfuscator/macros/encrypted-constants/aw-encbuf) | Total na forma simples. Com chave, a chave entre chaves dá erro. |
| `LPH_ENCFUNC`, `LPH_FUNCENC` | [AW_ENCFUNC](/obfuscator/macros/encrypted-functions/aw-encfunc) | Parcial. Cifra as strings e números da função, não o fluxo nem os nomes. Chave errada dá o erro `invalid` na chamada. |
| `LPH_NO_VIRTUALIZE` | [AW_NO_VIRTUALIZE](/obfuscator/macros/virtualization/aw-no-virtualize) | Total. A função tem de ser fechada, sem variáveis de fora. |
| `LPH_JIT`, `LPH_JIT_MAX` | [AW_NO_VIRTUALIZE](/obfuscator/macros/virtualization/aw-no-virtualize) | Parcial. Os dois fazem o mesmo que `LPH_NO_VIRTUALIZE`: a função fica como Luau normal, fora da VM. Não há versão mais ou menos agressiva. |
| `LPH_NO_UPVALUES` | [AW_NO_UPVALUES](/obfuscator/macros/virtualization/aw-no-upvalues) | Parcial. As variáveis de fora que são constantes viram o valor delas. Qualquer outra captura dá erro. |
| `LPH_ASSUME` | [AW_ASSUME](/obfuscator/macros/compiler-control/aw-assume) | Parcial. A leitura é trocada pelo valor prometido, que só pode ser um literal. |
| `LPH_OPAQUE` | [AW_OPAQUE](/obfuscator/macros/compiler-control/aw-opaque) | Total. Nunca vira o literal. |
| `LPH_REWRITE` | [AW_REWRITE](/obfuscator/macros/compiler-control/aw-rewrite) | Parcial. Só `bxor`, `band`, `bor` e `bnot` do `bit32`, com os níveis `"fast"`, `"standard"` e `"strong"`. |
| `LPH_ATTRIBUTES` | [AW_ATTRIBUTES](/obfuscator/macros/attributes/aw-attributes) | Total para o contêiner. Os atributos de dentro têm de ser escritos como `AW_*`. |

## Não aceito

Estas formas dão erro de build. Nada é ignorado em silêncio.

- Atributos sem o prefixo `AW_`. Escreva `LPH_ATTRIBUTES(AW_VM(NONE))`, e não `LPH_ATTRIBUTES(VM(NONE))`. A mensagem é `VM não é um atributo conhecido de LPH_ATTRIBUTES (atributos: AW_VM, AW_PRESET, ...)`.
- `VM(OPAL)` e `VM(ONYX)`. Use `AW_VM(DEFAULT)` e `AW_VM(STRONG)`.
- Outros nomes `LPH_*`, como `LPH_STACKALLOC` e `LPH_PRECHECK`. A mensagem é `LPH_STACKALLOC não é uma macro usada como chamada direta (regra: os prefixos AW_ e LPH_ são reservados; um nome seu precisa ser declarado ou atribuído no script)`.
- Formas de atributo que ainda não existem: `EXTRACT(GLOBALS)`, `EXTRACT(CONSTANTS)` e `REWRITE_NAMECALLS` em [AW_TRANSFORM](/obfuscator/macros/attributes/aw-transform).
- `AW_OPTIMIZE(0)` e `AW_OPTIMIZE(2)`. Só o nível 1 existe.

## Sem ofuscar

Se o seu script usa os nomes `LPH_*`, o bloco de atalhos precisa definir esses nomes. Escreva como globais, nunca como `local`. Veja [Macros](/obfuscator/macros).

```luau
if not LPH_OBFUSCATED then
    LPH_ENCSTR = function(s) return s end
    LPH_NO_VIRTUALIZE = function(f) return f end
end
```

## Exemplo

As duas linhas fazem a mesma coisa:

```luau
local f = LPH_NO_VIRTUALIZE(function(n) return n * 2 end)
local g = AW_NO_VIRTUALIZE(function(n) return n * 2 end)
```
