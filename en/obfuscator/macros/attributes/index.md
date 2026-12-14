---
title: "Attributes"
description: "Obfuscation options written at the top of a file or a function, inside AW_ATTRIBUTES."
order: 60
---

Attributes are obfuscation options written as the first statement of a file or a function, always inside the `AW_ATTRIBUTES` container. A misused attribute is a build error that names the attribute and the line.

| Macro | Signature | Purpose |
|---|---|---|
| [AW_ATTRIBUTES](/obfuscator/macros/attributes/aw-attributes) | `void AW_ATTRIBUTES(attribute: attribute call, ...)` | Groups the attributes of one file or function. |
| [AW_VM](/obfuscator/macros/attributes/aw-vm) | `void AW_VM(mode: NONE \| DEFAULT \| STRONG)` | Chooses the virtual machine of the file. |
| [AW_PRESET](/obfuscator/macros/attributes/aw-preset) | `void AW_PRESET(level: FAST \| BALANCED \| SECURE)` | Gives the file the protection of one engine preset. |
| [AW_OPTIMIZE](/obfuscator/macros/attributes/aw-optimize) | `void AW_OPTIMIZE(level: integer)` | Accepts only level `1`, which is what the engine already does. |
| [AW_TRANSFORM](/obfuscator/macros/attributes/aw-transform) | `void AW_TRANSFORM(form: CONTROL_FLOW)` | Transforms the code of a file built without the VM. |
| [AW_INLINE](/obfuscator/macros/attributes/aw-inline) | `void AW_INLINE(enabled: true)` | Replaces each call of a function with the expression it returns. |
| [AW_UNROLL](/obfuscator/macros/attributes/aw-unroll) | `void AW_UNROLL(enabled: true)` | Replaces short numeric `for` loops with copies of their body. |
| [AW_ERROR_HANDLING](/obfuscator/macros/attributes/aw-error-handling) | `void AW_ERROR_HANDLING(enabled: boolean)` | Chooses whether errors carry the line of your file. |
