---
title: "Error"
description: "The shape of an error response."
order: 50
---

# Object: Error

The body of every error response. Errors that happen after the charge also carry `job_id`, `status` and, when the value already came back, `refunded`. See [ErrorCode](/obfuscator/api/enum/error-code).

## Fields

---

```txt
string error
```
Readable message. It can change: do not depend on its text.

```txt
string code
```
Stable code, when there is one. Some errors have no `code`.

```txt
string hint
```
A tip, present in some errors, for example when the key is missing.

```txt
string job_id
```
The job, in errors that happen after the charge.

```txt
string status
```
`failed`, in errors that carry a `job_id`.

```txt
boolean refunded
```
`true` when the charge already came back.

## Example

```json
{
  "error": "o motor não respondeu a tempo",
  "job_id": "8c1e2f4a-6b3d-4e5f-9a7b-1c2d3e4f5a6b",
  "status": "failed",
  "refunded": true
}
```
