---
title: "Scope"
description: "APIキーの2つの権限です。"
order: 40
---

# Enum: Scope

スコープは、キーに付与される権限です。詳しくは[認証](/obfuscator/getting-started/authentication)を参照してください。

## Values

---

| Value | 許可される操作 |
|---|---|
| `obf.write` | `POST /obf/v1/jobs`（難読化。クォータまたはクレジットを消費します）。 |
| `obf.read` | `GET /obf/v1/jobs/ID`、`GET /obf/v1/jobs/ID/result`、`GET /obf/v1/usage`。 |

ルートに必要なスコープを持たないキーでアクセスすると `403` が返ります。

```json
{ "error": "missing scope obf.write", "code": "42501" }
```

- ビルド時に難読化を行うサーバーには、`obf.write` と `obf.read` の両方が必要です。
- 残りクォータを表示するだけのパネルには `obf.read` だけで足ります。このキーが漏えいしても、第三者があなたのクォータを消費することはできません。
