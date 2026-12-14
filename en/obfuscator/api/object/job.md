---
title: "Job"
description: "The job returned by GET /obf/v1/jobs/ID."
order: 10
---

# Object: Job

The `data` of [Get a job](/obfuscator/api/category/jobs). The original code is not stored: only its SHA-256 and its size.

## Fields

---

```txt
string id
```
The job identifier.

```txt
string status
```
`processing`, `completed` or `failed`. See [JobStatus](/obfuscator/api/enum/job-status).

```txt
string preset
```
The preset used. See [Preset](/obfuscator/api/enum/preset).

```txt
object charge
```
What was charged: `runs` (from the quota) and `cents` (from the credit). In a `failed` job the value already came back and the ledger shows the refund.

```txt
integer input_bytes
```
Size of the script you sent.

```txt
integer output_bytes
```
Size of the output.

```txt
object report
```
Summary of what the obfuscator applied.

```txt
string engine_version
```
Version of the obfuscator.

```txt
string | null error
```
The failure reason when `failed`, for example `timeout` for a job that got stuck.

```txt
integer duration_ms
```
How long the obfuscation took, in milliseconds.

```txt
date created_at
```
When the job was created.

```txt
date finished_at
```
When the job ended.

```txt
date expires_at
```
Until when the result can be downloaded.

```txt
boolean result_available
```
`true` if the result can still be downloaded.

## Example

```json
{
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
```
