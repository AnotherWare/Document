---
title: "LPH compatibility"
description: "Which LPH_ names the obfuscator accepts, which AW_ macro each one maps to, and where the match is partial."
order: 10
---

Names starting with `LPH_` are accepted for scripts written for Luraph. Each one is read as the equivalent `AW_*` macro, and everything on that macro's page applies. New scripts should use the `AW_*` names.

## Names

| LPH name | Macro | Match |
|---|---|---|
| `LPH_OBFUSCATED` | [AW_OBFUSCATED](/obfuscator/macros/compile-values/aw-obfuscated) | Full. |
| `LPH_LINE` | [AW_LINE](/obfuscator/macros/compile-values/aw-line) | Full. |
| `LPH_VERSION` | [AW_VERSION](/obfuscator/macros/compile-values/aw-version) | Partial. The number is the version of this engine, so a test like `LPH_VERSION >= 15` receives this engine's number. |
| `LPH_ENCSTR`, `LPH_STRENC` | [AW_ENCSTR](/obfuscator/macros/encrypted-constants/aw-encstr) | Full in the simple form. With a key, a key in braces `"{...}"` is an error. |
| `LPH_ENCNUM`, `LPH_NUMENC` | [AW_ENCNUM](/obfuscator/macros/encrypted-constants/aw-encnum) | Full, both forms. |
| `LPH_ENCBUF`, `LPH_BUFENC` | [AW_ENCBUF](/obfuscator/macros/encrypted-constants/aw-encbuf) | Full in the simple form. With a key, a key in braces is an error. |
| `LPH_ENCFUNC`, `LPH_FUNCENC` | [AW_ENCFUNC](/obfuscator/macros/encrypted-functions/aw-encfunc) | Partial. Encrypts the strings and numbers of the function, not its flow or names. A wrong key raises `invalid` on the call. |
| `LPH_NO_VIRTUALIZE` | [AW_NO_VIRTUALIZE](/obfuscator/macros/virtualization/aw-no-virtualize) | Full. The function must be closed, with no outer variables. |
| `LPH_JIT`, `LPH_JIT_MAX` | [AW_NO_VIRTUALIZE](/obfuscator/macros/virtualization/aw-no-virtualize) | Partial. Both do the same as `LPH_NO_VIRTUALIZE`: the function stays plain Luau, outside the VM. There is no more or less aggressive version. |
| `LPH_NO_UPVALUES` | [AW_NO_UPVALUES](/obfuscator/macros/virtualization/aw-no-upvalues) | Partial. Outer variables that are constants become their value. Any other capture is an error. |
| `LPH_ASSUME` | [AW_ASSUME](/obfuscator/macros/compiler-control/aw-assume) | Partial. The read is replaced by the promised value, which must be a literal. |
| `LPH_OPAQUE` | [AW_OPAQUE](/obfuscator/macros/compiler-control/aw-opaque) | Full. Never becomes the literal. |
| `LPH_REWRITE` | [AW_REWRITE](/obfuscator/macros/compiler-control/aw-rewrite) | Partial. Only `bxor`, `band`, `bor` and `bnot` of `bit32`, with levels `"fast"`, `"standard"` and `"strong"`. |
| `LPH_ATTRIBUTES` | [AW_ATTRIBUTES](/obfuscator/macros/attributes/aw-attributes) | Full for the container. The attributes inside must be written as `AW_*`. |

## Not accepted

These forms are build errors. Nothing is ignored silently.

- Attributes without the `AW_` prefix. Write `LPH_ATTRIBUTES(AW_VM(NONE))`, not `LPH_ATTRIBUTES(VM(NONE))`. The message is `VM não é um atributo conhecido de LPH_ATTRIBUTES (atributos: AW_VM, AW_PRESET, ...)`.
- `VM(OPAL)` and `VM(ONYX)`. Use `AW_VM(DEFAULT)` and `AW_VM(STRONG)`.
- Other `LPH_*` names, such as `LPH_STACKALLOC` and `LPH_PRECHECK`. The message is `LPH_STACKALLOC não é uma macro usada como chamada direta (regra: os prefixos AW_ e LPH_ são reservados; um nome seu precisa ser declarado ou atribuído no script)`.
- Attribute forms that do not exist yet: `EXTRACT(GLOBALS)`, `EXTRACT(CONSTANTS)` and `REWRITE_NAMECALLS` in [AW_TRANSFORM](/obfuscator/macros/attributes/aw-transform).
- `AW_OPTIMIZE(0)` and `AW_OPTIMIZE(2)`. Only level 1 exists.

## Without obfuscation

If your script uses the `LPH_*` names, the shim block must define those names. Write them as globals, never `local`. See [Macros](/obfuscator/macros).

```luau
if not LPH_OBFUSCATED then
    LPH_ENCSTR = function(s) return s end
    LPH_NO_VIRTUALIZE = function(f) return f end
end
```

## Example

Both lines do the same:

```luau
local f = LPH_NO_VIRTUALIZE(function(n) return n * 2 end)
local g = AW_NO_VIRTUALIZE(function(n) return n * 2 end)
```
