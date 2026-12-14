---
title: "Encrypted constants"
description: "Macros that keep one specific string, number or buffer out of the plain output."
order: 30
---

The obfuscator already protects every constant of the script; these macros mark one literal explicitly, and the key forms tie it to a value that only exists at runtime. Without obfuscation the names do not exist, so add the shim block from [Macros](/obfuscator/macros) when the script must also run unobfuscated.

| Macro | Signature | Purpose |
|---|---|---|
| [AW_ENCSTR](/obfuscator/macros/encrypted-constants/aw-encstr) | `string AW_ENCSTR(text, [key, value])` | A string stored encrypted; the key form opens it only with the right runtime value. |
| [AW_ENCNUM](/obfuscator/macros/encrypted-constants/aw-encnum) | `number AW_ENCNUM(n, [checks])` | A number kept out of the plain output; the checks form opens it only when runtime checks match. |
| [AW_ENCBUF](/obfuscator/macros/encrypted-constants/aw-encbuf) | `buffer AW_ENCBUF(text, [key, value])` | A `buffer` with the bytes of an encrypted string. |
| [AW_ONCESTR](/obfuscator/macros/encrypted-constants/aw-oncestr) | `string AW_ONCESTR(text)` | A string the build guarantees is read only once, at the top level. Not in `minimum`. |
