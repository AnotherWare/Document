---
title: "Jobs"
description: "ジョブの作成、ジョブの取得、結果の取得を行います。"
order: 10
---

## Endpoints

---

### ジョブの作成

```txt
POST /obf/v1/jobs   [obf.write]
```
スクリプトを難読化し、同じレスポンスで結果を返します。クォータまたはプリペイドクレジットが消費されます。

| Option | Type | 説明 | デフォルト |
|---|---|---|---|
| `source` | string | Luauコード。空にはできません。UTF-8で最大 512 000 バイト（現行の値、テスト中）。 | 必須 |
| `preset` | string | `minimum`、`balanced`、`strong`、`maximum` のいずれか。詳しくは[Preset](/obfuscator/api/enum/preset)を参照してください。 | 必須 |
| `seed` | integer | 0以上の整数。`source`、プリセット、`seed` が同じであれば、同じ出力になります。 | 実行のたびに異なる出力 |
| `minify` | boolean | `true` ではコンパクトな出力になります。`false` では改行を含むテキストになります。保護の強度は変わりません。 | `true` |

レスポンス: `201 Created`。

| Key | 説明 |
|---|---|
| `job_id` | ジョブの識別子。後でジョブを取得するために保管してください。 |
| `status` | 成功したレスポンスでは常に `completed`。 |
| `charge` | 課金内容。`runs`（クォータから。0、1、2のいずれか）と `cents`（プリペイドクレジットから）。 |
| `balance_cents` | この課金後のプリペイドクレジット（セント単位）。 |
| `quota` | 月間クォータ。詳しくは[Quota](/obfuscator/api/object/quota)を参照してください。 |
| `output` | 難読化されたスクリプト。 |
| `report` | 難読化エンジンが適用した内容のサマリー。 |
| `engine_version` | 出力を生成した難読化エンジンのバージョン。 |

| Status | Code | 発生条件 |
|---|---|---|
| `400` | none | ボディが不正です。`source` がない、未知のプリセット、負の `seed`、`minify` がブール値でない、のいずれかです。課金されません。 |
| `402` | `AW402` | クォータがなく、クレジットも不足しています。課金されません。 |
| `403` | `AW403` | プランを超えるプリセットで、プリペイドクレジットもありません。課金されません。 |
| `413` | none | スクリプトが 500 KB を超えています。課金されません。 |
| `413` | none | 出力が 4 MB を超えています。課金は返却されます。 |
| `422` | none | コードに構文エラーがあります。課金は返却されます。 |
| `429` | `AW429` | 処理中のジョブがすでに2件あります。課金されません。 |
| `502` | none | 難読化エンジンから想定外の応答がありました。課金は返却されます。 |
| `503` | none | 難読化エンジンが混み合っているか、停止しています。課金は返却されます。 |
| `503` | none | ジョブを終了できませんでした（まれに発生します）。課金は3分以内に自動的に返却されます。 |
| `504` | none | 難読化に時間がかかりすぎました。課金は返却されます。 |

認証エラーも該当します。`401`、`42501` を伴う `403`、`53400` を伴う `429` です。詳しくは[ErrorCode](/obfuscator/api/enum/error-code)を参照してください。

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

構文エラーの場合は `422` が返ります。

```json
{
  "error": "falha ao analisar o Luau: error occurred while creating ast: unexpected token `(`. (starting from line 3, character 8 and ending on line 3, character 9)\nadditional information: expected `)` to close function call",
  "job_id": "1f2e3d4c-5b6a-4978-8a9b-0c1d2e3f4a5b",
  "status": "failed",
  "refunded": true
}
```

---

### ジョブの取得

```txt
GET /obf/v1/jobs/ID   [obf.read]
```
自分のジョブの状態とデータを返します。たとえば、`POST` のレスポンスが届く前に接続が切れた場合に使います。課金は発生しません。

| Option | Type | 説明 | デフォルト |
|---|---|---|---|
| `ID` | string | パスに指定するジョブの識別子。確認できるのは自分のアカウントのジョブのみです。 | 必須 |

レスポンス: `200 OK`。`data` は[Job](/obfuscator/api/object/job)です。

| Key | 説明 |
|---|---|
| `id`, `status`, `preset` | ジョブの識別子、状態、プリセット。 |
| `charge`, `input_bytes`, `output_bytes` | 課金内容、スクリプトと出力のサイズ。 |
| `report`, `engine_version`, `error` | 難読化のサマリー、難読化エンジンのバージョン、失敗理由。 |
| `duration_ms`, `created_at`, `finished_at`, `expires_at`, `result_available` | 所要時間、結果の有効期限、結果をまだダウンロードできるかどうか。 |

| Status | Code | 発生条件 |
|---|---|---|
| `400` | `22023` | `unknown job`: ジョブが存在しないか、別のアカウントのジョブです。 |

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

### 結果の取得

```txt
GET /obf/v1/jobs/ID/result   [obf.read]
```
完了したジョブの難読化済みスクリプトを返します。結果は、ジョブの終了から24時間取得できます（現行の値、テスト中）。課金は発生しません。

| Option | Type | 説明 | デフォルト |
|---|---|---|---|
| `ID` | string | パスに指定するジョブの識別子。 | 必須 |

レスポンス: `200 OK`。

| Key | 説明 |
|---|---|
| `id` | ジョブの識別子。 |
| `output` | 難読化されたスクリプト。 |
| `output_sha256` | 出力のSHA-256（16進数）。保存したファイルと比較する際は、大文字と小文字を区別しないでください。 |
| `engine_version` | 難読化エンジンのバージョン。 |
| `expires_at` | 結果をダウンロードできる期限。 |

| Status | Code | 発生条件 |
|---|---|---|
| `400` | `22023` | `result not available`: ジョブが未完了、失敗、別のアカウントのジョブ、または24時間より古いジョブです。もう一度難読化してください。 |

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
