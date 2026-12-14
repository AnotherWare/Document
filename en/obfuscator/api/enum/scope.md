---
title: "Scope"
description: "The two permissions of an API key."
order: 40
---

# Enum: Scope

A scope is a permission of the key. See [Authentication](/obfuscator/getting-started/authentication).

## Values

---

| Value | Allows |
|---|---|
| `obf.write` | `POST /obf/v1/jobs` (obfuscate; spends quota or credit). |
| `obf.read` | `GET /obf/v1/jobs/ID`, `GET /obf/v1/jobs/ID/result` and `GET /obf/v1/usage`. |

A key without the scope of the route gets `403`:

```json
{ "error": "missing scope obf.write", "code": "42501" }
```

- A server that obfuscates at build time needs `obf.write` and `obf.read`.
- A panel that only shows the remaining quota needs only `obf.read`: if that key leaks, nobody can spend your quota with it.
