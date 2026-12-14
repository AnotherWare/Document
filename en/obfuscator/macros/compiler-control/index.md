---
title: "Compiler control"
description: "Macros used inside expressions to promise a value, hide a condition or rewrite a bit operation."
order: 70
---

These macros are used inside expressions, like a function that returns a value, and the obfuscator replaces each call during the build. Without obfuscation the names are `nil`, so add the shim block from [Macros](/obfuscator/macros) when the script must also run unobfuscated.

| Macro | Signature | Purpose |
|---|---|---|
| [AW_ASSUME](/obfuscator/macros/compiler-control/aw-assume) | `any AW_ASSUME(read: name \| indexed name, value: literal)` | Replaces a read with the literal you promise it holds; the read is not in the output. |
| [AW_OPAQUE](/obfuscator/macros/compiler-control/aw-opaque) | `boolean AW_OPAQUE(value: true \| false)` | A `true` or `false` computed at run time, so the code does not show it. |
| [AW_REWRITE](/obfuscator/macros/compiler-control/aw-rewrite) | `number AW_REWRITE(op: bit32 call, level: string literal)` | A `bxor`, `band`, `bor` or `bnot` computed by an equivalent mix of operations. |
