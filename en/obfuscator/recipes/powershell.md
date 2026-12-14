---
title: "Obfuscate a file in PowerShell"
description: "Obfuscate a .lua file on Windows, with nothing to install."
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

- `Get-Content -Raw -Encoding UTF8` reads the whole file as UTF-8.
- The body goes as UTF-8 bytes, so accents do not break.
- The result is saved to `my_script.obf.lua`.

To check the SHA-256 of the saved file:

```shell
Get-FileHash .\my_script.obf.lua
```

Compare it with `output_sha256` from the result. See [Jobs](/obfuscator/api/category/jobs). On Linux or macOS, use the [curl recipe](/obfuscator/recipes/curl).
