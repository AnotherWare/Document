---
title: "Jobs"
description: "Create a job, get a job and get its result."
order: 10
---

## Endpoints

---

### Create a job

```txt
POST /obf/v1/jobs   [obf.write]
```
Obfuscates a script and returns the result in the same response. It charges the quota or the prepaid credit.

| Option | Type | Description | Default |
|---|---|---|---|
| `source` | string | The Luau code, not empty. Up to 512 000 bytes in UTF-8 (current value, in testing). | Required |
| `preset` | string | `minimum`, `balanced`, `strong` or `maximum`. See [Preset](/obfuscator/api/enum/preset). | Required |
| `seed` | integer | Integer greater than or equal to 0. The same `source`, preset and `seed` give the same output. | Different output each run |
| `minify` | boolean | `true` gives a compact output. `false` gives text with line breaks. The protection is the same. | `true` |

Response: `201 Created`.

| Key | Description |
|---|---|
| `job_id` | The job identifier. Keep it to get the job later. |
| `status` | Always `completed` in a successful response. |
| `charge` | What was charged: `runs` (from the quota, 0, 1 or 2) and `cents` (from the prepaid credit). |
| `balance_cents` | Prepaid credit after this charge, in cents. |
| `quota` | The monthly quota. See [Quota](/obfuscator/api/object/quota). |
| `output` | The obfuscated script. |
| `report` | Summary of what the obfuscator applied. |
| `engine_version` | Version of the obfuscator that made the output. |

| Status | Code | When |
|---|---|---|
| `400` | none | Invalid body: no `source`, unknown preset, negative `seed` or `minify` not boolean. Nothing charged. |
| `402` | `AW402` | No quota and not enough credit. Nothing charged. |
| `403` | `AW403` | Preset above your plan and no prepaid credit. Nothing charged. |
| `413` | none | Script above 500 KB. Nothing charged. |
| `413` | none | Output above 4 MB. Charge refunded. |
| `422` | none | Syntax error in your code. Charge refunded. |
| `429` | `AW429` | You already have 2 jobs in progress. Nothing charged. |
| `502` | none | Unexpected answer from the obfuscator. Charge refunded. |
| `503` | none | Obfuscator busy or down. Charge refunded. |
| `503` | none | The job could not be closed (rare). The charge comes back by itself within 3 minutes. |
| `504` | none | The obfuscation took too long. Charge refunded. |

Authentication errors also apply: `401`, `403` with `42501` and `429` with `53400`. See [ErrorCode](/obfuscator/api/enum/error-code).

```shell
curl -X POST "https://api.anotherware.net/obf/v1/jobs" \
  -H "Authorization: Bearer $AW_KEY" \
  -H "Content-Type: application/json" \
  -d '{"source": "print(\"oi\")", "preset": "strong", "seed": 7}'
```

```json output Response
{
  "data": {
    "job_id": "8c1e2f4a-6b3d-4e5f-9a7b-1c2d3e4f5a6b",
    "status": "completed",
    "charge": { "runs": 1, "cents": 0 },
    "balance_cents": 500,
    "quota": {
      "allowance": 25,
      "used": 4,
      "remaining": 21,
      "max_preset": "strong",
      "resets_at": "2027-01-01T00:00:00"
    },
    "output": "local a,b,c=... (script ofuscado) ...",
    "report": { "locals_renamed": 0, "strings_encrypted": 1, "chunk_virtualized": true, "...": "..." },
    "engine_version": "awve-0.1.0"
  }
}
```

A syntax error answers `422`:

```json
{
  "error": "falha ao analisar o Luau: error occurred while creating ast: unexpected token `(`. (starting from line 3, character 8 and ending on line 3, character 9)\nadditional information: expected `)` to close function call",
  "job_id": "1f2e3d4c-5b6a-4978-8a9b-0c1d2e3f4a5b",
  "status": "failed",
  "refunded": true
}
```

---

### Get a job

```txt
GET /obf/v1/jobs/ID   [obf.read]
```
Returns the state and data of one of your jobs, for example when your connection dropped before the `POST` answer arrived. It does not charge.

| Option | Type | Description | Default |
|---|---|---|---|
| `ID` | string | The job identifier, in the path. You only see jobs of your own account. | Required |

Response: `200 OK`. `data` is a [Job](/obfuscator/api/object/job).

| Key | Description |
|---|---|
| `id`, `status`, `preset` | Identifier, state and preset of the job. |
| `charge`, `input_bytes`, `output_bytes` | What was charged and the sizes of the script and of the output. |
| `report`, `engine_version`, `error` | Summary of the obfuscation, obfuscator version and failure reason. |
| `duration_ms`, `created_at`, `finished_at`, `expires_at`, `result_available` | Timing, result expiry and whether the result can still be downloaded. |

| Status | Code | When |
|---|---|---|
| `400` | `22023` | `unknown job`: the job does not exist or belongs to another account. |

```shell
curl "https://api.anotherware.net/obf/v1/jobs/8c1e2f4a-6b3d-4e5f-9a7b-1c2d3e4f5a6b" \
  -H "Authorization: Bearer $AW_KEY"
```

```json output Response
{
  "data": {
    "id": "8c1e2f4a-6b3d-4e5f-9a7b-1c2d3e4f5a6b",
    "status": "completed",
    "preset": "strong",
    "charge": { "runs": 1, "cents": 0 },
    "input_bytes": 2048,
    "output_bytes": 70936,
    "report": { "...": "..." },
    "engine_version": "awve-0.1.0",
    "error": null,
    "duration_ms": 812,
    "created_at": "2026-12-10T18:02:11.482+00:00",
    "finished_at": "2026-12-10T18:02:12.301+00:00",
    "expires_at": "2026-12-11T18:02:12.301+00:00",
    "result_available": true
  }
}
```

---

### Get the result

```txt
GET /obf/v1/jobs/ID/result   [obf.read]
```
Returns the obfuscated script of a finished job. The result is available for 24 hours after the job ends (current value, in testing). It does not charge.

| Option | Type | Description | Default |
|---|---|---|---|
| `ID` | string | The job identifier, in the path. | Required |

Response: `200 OK`.

| Key | Description |
|---|---|
| `id` | The job identifier. |
| `output` | The obfuscated script. |
| `output_sha256` | SHA-256 of the output, in hexadecimal. Compare it with the saved file, ignoring case. |
| `engine_version` | Version of the obfuscator. |
| `expires_at` | Until when the result can be downloaded. |

| Status | Code | When |
|---|---|---|
| `400` | `22023` | `result not available`: the job did not finish, failed, belongs to another account or is older than 24 hours. Obfuscate again. |

```shell
curl "https://api.anotherware.net/obf/v1/jobs/8c1e2f4a-6b3d-4e5f-9a7b-1c2d3e4f5a6b/result" \
  -H "Authorization: Bearer $AW_KEY"
```

```json output Response
{
  "data": {
    "id": "8c1e2f4a-6b3d-4e5f-9a7b-1c2d3e4f5a6b",
    "output": "local a,b,c=... (script ofuscado) ...",
    "output_sha256": "9f2c4e1a7b3d5f608e1c2d3b4a5f6e7d8c9b0a1f2e3d4c5b6a7f8e9d0c1b2a3f",
    "engine_version": "awve-0.1.0",
    "expires_at": "2026-12-11T18:02:12.301+00:00"
  }
}
```
