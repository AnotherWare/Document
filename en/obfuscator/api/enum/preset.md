---
title: "Preset"
description: "The four protection levels, with their quota use and credit price."
order: 10
---

# Enum: Preset

The `preset` option of [Create a job](/obfuscator/api/category/jobs). A run with the same `source`, preset and `seed` gives the same output, in every preset.

## Values

---

| Value | Quota runs | Credit price | Use |
|---|---|---|---|
| `minimum` | 1 | US$ 0.05 (`5` cents) | Tests and simple scripts. |
| `balanced` | 1 | US$ 0.10 (`10` cents) | Text that must not stay exposed. |
| `strong` | 1 | US$ 0.20 (`20` cents) | Recommended for scripts you sell. |
| `maximum` | 2 | US$ 0.50 (`50` cents) | Your most valuable code. |

- The quota covers presets up to `quota.max_preset`. Prepaid credit pays any preset.
- The size fee is charged on credit only, for each full 50 KB. See [Usage](/obfuscator/api/object/object-usage).
- An unknown value answers `400`. See [ErrorCode](/obfuscator/api/enum/error-code).

```json
{ "source": "print('oi')", "preset": "strong" }
```
