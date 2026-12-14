---
title: "JobStatus"
description: "POST から結果の削除までのジョブの状態です。"
order: 20
---

# Enum: JobStatus

[Job](/obfuscator/api/object/job) の `status` フィールドです。

## Values

---

| Value | 意味 |
|---|---|
| `processing` | 難読化エンジンが処理中です。通常は数秒で終わります。 |
| `completed` | 完了しました。結果は24時間ダウンロードできます。 |
| `failed` | 失敗しました。課金はすでに返却されているか、3分以内に返却されます。 |

```txt
POST /jobs --> processing --> completed --(24 h)--> result deleted
                          \-> failed (charge refunded)
```

- ジョブが `processing` のままなのは、難読化エンジンが処理している間だけです。
- 3分を超えて止まったジョブは、次回の取得時（または次の `POST /obf/v1/jobs` 時）に `error: "timeout"` の `failed` となり、課金は返却されます。
- 24時間が経過すると結果は削除されます。ジョブのデータは残り、`result_available: false` になります。
- `POST` のレスポンスにはすでに完了したジョブが含まれています。レスポンスを受け取り損ねた場合にのみ、ジョブを取得してください。

時間の値は現行の値で、テスト中です。

```json
{ "id": "8c1e2f4a-6b3d-4e5f-9a7b-1c2d3e4f5a6b", "status": "failed", "preset": "strong", "error": "timeout", "result_available": false }
```
