---
title: "ErrorCode"
description: "Every HTTP status and code of the API, with what to do."
order: 30
---

# Enum: ErrorCode

Decide by the status and the `code`, not by the text of `error`. The shape of the body is in [Error](/obfuscator/api/object/error).

## Values

---

| Status | Code | Meaning | Charged | What to do |
|---|---|---|---|---|
| `400` | none | Invalid `POST` body: no `source`, unknown preset, negative `seed` or `minify` not boolean. | No | Fix the request. Do not repeat it unchanged. |
| `400` | `22023` | `unknown job`: the job does not exist or belongs to another account. | Does not apply | Check the id. |
| `400` | `22023` | `result not available`: the job did not finish, failed, belongs to another account or is older than 24 hours. | Does not apply | Obfuscate again. |
| `401` | none | `chave ausente`: no `Authorization` header. | Does not apply | Send `Authorization: Bearer awo_...`. |
| `401` | `28000` | `invalid credential`: wrong, revoked or expired key. | Does not apply | Create or regenerate the key. Retrying with the same key does not help. |
| `402` | `AW402` | `insufficient credits`: no quota and not enough credit. | No | Wait for the quota to reset (first day of the month, UTC), add credit or change plan. |
| `403` | `42501` | `missing scope obf.write`: the key does not have the scope. | Does not apply | Create a key with the scope. |
| `403` | `AW403` | `preset not in plan`: preset above your plan and no credit. | No | Use a preset covered by `quota.max_preset` or add credit. |
| `404` | none | `rota não encontrada`: route or method that does not exist. | Does not apply | Check the URL. |
| `404` | none | `versão desconhecida`: version other than `v1`. | Does not apply | Use `/obf/v1`. |
| `413` | none | `script acima de 500 KB`: script above 512 000 bytes (current value, in testing). | No | Split the script. |
| `413` | none | `output_too_large`: output above 4 096 000 bytes (current value, in testing). | Refunded | Use a lighter preset or split the script. |
| `422` | none | Syntax error in your code. The message says the line and character. | Refunded | Fix the code and send again. |
| `429` | `53400` | `rate limit exceeded`: per-minute limit of the key. | Does not apply | Wait for the clock minute to change. |
| `429` | `AW429` | `too many jobs in progress`: 2 jobs of yours in progress (current value, in testing). | No | Wait for one to finish. Send files one at a time. |
| `500` | none | Unexpected error, with no fixed text. | Does not apply | Try again. If it repeats, contact support with the `job_id`, if any. Check the ledger. |
| `502` | none | `motor indisponível`: unexpected answer from the obfuscator. | Refunded | Try again. |
| `503` | none | `motor indisponível`: obfuscator busy or down. | Refunded | Try again in a few seconds. |
| `503` | none | `não foi possível fechar o job`: failed to close the job (rare). | Comes back within 3 minutes | Wait 3 minutes and get the job. Do not send the `POST` again right away. |
| `504` | none | `o motor não respondeu a tempo`: the obfuscation took more than 55 seconds (current value, in testing). | Refunded | Use a lighter preset or a smaller script. |

- Errors after the charge also carry `job_id`, `status: "failed"` and, when the value already came back, `refunded: true`.
- For `502`, `503` and `504`, retry waiting 1 s, 2 s and 4 s, and stop after 4 attempts.
- A `503` that has a `job_id` and no `refunded` is the close failure: do not send the `POST` again before the 3 minutes, so you do not pay twice.
- Do not retry `400`, `401`, `402`, `403`, `404`, `413` and `422` without changing something.

```json
{ "error": "preset not in plan", "code": "AW403" }
```

See also [Errors and retries](/obfuscator/getting-started/errors-and-retries).
