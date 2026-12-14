---
title: "Compile values"
description: "Names the obfuscator replaces with a value - whether the script is obfuscated, the source line and the engine version."
order: 20
---

These macros take no arguments: you write the name and the obfuscator replaces it with a value during the build. Without obfuscation the names are `nil`, so add the shim block from [Macros](/obfuscator/macros) when the script must also run unobfuscated.

| Macro | Signature | Purpose |
|---|---|---|
| [AW_OBFUSCATED](/obfuscator/macros/compile-values/aw-obfuscated) | `boolean AW_OBFUSCATED` | `true` in the build; `if AW_OBFUSCATED then` keeps only the live branch. |
| [AW_LINE](/obfuscator/macros/compile-values/aw-line) | `number AW_LINE` | The line where it is written, in the file you sent. |
| [AW_VERSION](/obfuscator/macros/compile-values/aw-version) | `number AW_VERSION` | The engine version as one number (`0.1.0` is `100`). |
