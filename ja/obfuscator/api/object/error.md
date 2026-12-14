---
title: "Error"
description: "エラーレスポンスの形式です。"
order: 50
---

# Object: Error

すべてのエラーレスポンスのボディです。課金後に発生したエラーには、`job_id`、`status` も含まれ、すでに返金された場合は `refunded` も含まれます。詳しくは[ErrorCode](/obfuscator/api/enum/error-code)を参照してください。

## Fields

---

```txt
string error
```
人が読めるメッセージです。変更される可能性があるため、テキストに依存しないでください。

```txt
string code
```
固定のコードです（ある場合のみ）。`code` を持たないエラーもあります。

```txt
string hint
```
ヒントです。キーがない場合など、一部のエラーに含まれます。

```txt
string job_id
```
課金後に発生したエラーに含まれる、対象のジョブです。

```txt
string status
```
`job_id` を含むエラーでは `failed` になります。

```txt
boolean refunded
```
課金がすでに返却された場合は `true` です。

## Example

```json
{
  "error": "o motor não respondeu a tempo",
  "job_id": "8c1e2f4a-6b3d-4e5f-9a7b-1c2d3e4f5a6b",
  "status": "failed",
  "refunded": true
}
```
