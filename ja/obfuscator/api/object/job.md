---
title: "Job"
description: "GET /obf/v1/jobs/ID が返すジョブです。"
order: 10
---

# Object: Job

[ジョブの取得](/obfuscator/api/category/jobs)の `data` です。元のコードは保存されず、SHA-256とサイズだけが保持されます。

## Fields

---

```txt
string id
```
ジョブの識別子です。

```txt
string status
```
`processing`、`completed`、`failed` のいずれかです。詳しくは[JobStatus](/obfuscator/api/enum/job-status)を参照してください。

```txt
string preset
```
使用したプリセットです。詳しくは[Preset](/obfuscator/api/enum/preset)を参照してください。

```txt
object charge
```
課金内容です。`runs`（クォータから）と `cents`（クレジットから）が含まれます。`failed` のジョブでは、課金はすでに返却されており、台帳に返金が記録されています。

```txt
integer input_bytes
```
送信したスクリプトのサイズです。

```txt
integer output_bytes
```
出力のサイズです。

```txt
object report
```
難読化エンジンが適用した内容のサマリーです。

```txt
string engine_version
```
難読化エンジンのバージョンです。

```txt
string | null error
```
`failed` の場合の失敗理由です。たとえば、止まったジョブでは `timeout` になります。

```txt
integer duration_ms
```
難読化にかかった時間（ミリ秒）です。

```txt
date created_at
```
ジョブが作成された日時です。

```txt
date finished_at
```
ジョブが終了した日時です。

```txt
date expires_at
```
結果をダウンロードできる期限です。

```txt
boolean result_available
```
結果をまだダウンロードできる場合は `true` です。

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
