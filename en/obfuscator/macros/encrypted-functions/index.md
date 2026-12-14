---
title: "Encrypted functions"
description: "A macro that encrypts every string and number of a function behind a key."
order: 50
---

One macro seals every string and number of a function under a build key; the function runs only when a runtime key matches. `AW_ENCRYPT` is another name for the same macro.

| Macro | Signature | Purpose |
|---|---|---|
| [AW_ENCFUNC](/obfuscator/macros/encrypted-functions/aw-encfunc) | `AW_ENCFUNC(f, key, rtKey)` | Encrypts the constants of `f`; a wrong `rtKey` makes the call raise `invalid`. Alias: `AW_ENCRYPT`. |
