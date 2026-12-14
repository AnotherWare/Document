---
title: "PowerShell でファイルを難読化する"
description: "Windows で、何もインストールせずに .lua ファイルを難読化します。"
order: 20
---

```shell
$body = @{ source = Get-Content -Raw -Encoding UTF8 .\my_script.lua; preset = "strong" } | ConvertTo-Json
$resp = Invoke-RestMethod -Method Post -Uri "https://api.anotherware.net/obf/v1/jobs" `
  -Headers @{ Authorization = "Bearer $env:AW_KEY" } -ContentType "application/json; charset=utf-8" `
  -Body ([System.Text.Encoding]::UTF8.GetBytes($body))
[System.IO.File]::WriteAllText("$PWD\my_script.obf.lua", $resp.data.output)
"Quota left: $($resp.data.quota.remaining)"
```

- `Get-Content -Raw -Encoding UTF8` はファイル全体を UTF-8 として読み込みます。
- 本文は UTF-8 のバイト列として送信するため、アクセント付き文字なども文字化けしません。
- 結果は `my_script.obf.lua` に保存されます。

保存したファイルの SHA-256 を確認するには、次のコマンドを使います。

```shell
Get-FileHash .\my_script.obf.lua
```

結果の `output_sha256` と比較してください。[Jobs](/obfuscator/api/category/jobs) を参照してください。Linux または macOS では、[curl のレシピ](/obfuscator/recipes/curl)を使ってください。
