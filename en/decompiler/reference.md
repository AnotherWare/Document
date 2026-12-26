---
title: "Reference"
description: "The endpoint, the errors and the limits of the decompiler API."
order: 20
---

## Endpoint

`POST https://api.anotherware.net/v1/decompile`

| `Content-Type` | Body |
|---|---|
| `application/json` | `{ "script": "BASE64" }` |
| `text/plain` | `BASE64` |

On success the response is `200`, with the code as plain text. It reads Luau bytecode from version 3 to 14.

## Errors

```json
{ "error": "invalid_bytecode", "message": "this is not Luau bytecode, or it is damaged" }
```

Decide by the status and `error`, not by the text of `message`.

| Status | `error` | What to do |
|---|---|---|
| `400` | `invalid_request`, `invalid_base64` | Fix the body. |
| `404`, `405` | `not_found`, `method_not_allowed` | Check the URL and use `POST`. |
| `408` | `body_too_slow` | Send it again. |
| `413` | `too_large` | The script is over the size limit. |
| `422` | `invalid_bytecode`, `unsupported_version` | Check that you sent the bytecode, not the source code. |
| `422` | `too_slow`, `too_complex` | This script is over the time or memory limit. |
| `429` | `too_many_requests` | Wait the seconds in `Retry-After` and try again. |
| `500` | `internal` | The decompiler failed on this script. Contact support. |
| `503` | `busy` | Wait the seconds in `Retry-After` and try again. |

## Limits

The API is public. The limits count per IP address.

| Limit | Current value, in testing |
|---|---|
| Requests per minute | 500 |
| Requests at the same time | 8 |
| Size of a request | 4 MB |
| Time per script | 10 seconds |
