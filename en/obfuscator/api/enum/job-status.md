---
title: "JobStatus"
description: "The states of a job, from the POST until the result is deleted."
order: 20
---

# Enum: JobStatus

The `status` field of a [Job](/obfuscator/api/object/job).

## Values

---

| Value | Meaning |
|---|---|
| `processing` | The obfuscator is working. It usually lasts a few seconds. |
| `completed` | Done. The result can be downloaded for 24 hours. |
| `failed` | Failed. The charge already came back, or comes back within 3 minutes. |

```txt
POST /jobs --> processing --> completed --(24 h)--> result deleted
                          \-> failed (charge refunded)
```

- A job stays in `processing` only while the obfuscator works.
- A job stuck for more than 3 minutes becomes `failed` with `error: "timeout"` on the next get (or the next `POST /obf/v1/jobs`), and the charge comes back.
- After 24 hours the result is deleted. The job data stays available, with `result_available: false`.
- The `POST` answer already has the finished job. Get the job only if you lost the answer.

Times are current values, in testing.

```json
{ "id": "8c1e2f4a-6b3d-4e5f-9a7b-1c2d3e4f5a6b", "status": "failed", "preset": "strong", "error": "timeout", "result_available": false }
```
