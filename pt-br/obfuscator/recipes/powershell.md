---
title: "Ofuscar um arquivo no PowerShell"
description: "Ofusque um arquivo .lua no Windows, sem instalar nada."
order: 20
---

```shell
$body = @{ source = Get-Content -Raw -Encoding UTF8 .\meu_script.lua; preset = "strong" } | ConvertTo-Json
$resp = Invoke-RestMethod -Method Post -Uri "https://api.anotherware.net/obf/v1/jobs" `
  -Headers @{ Authorization = "Bearer $env:AW_KEY" } -ContentType "application/json; charset=utf-8" `
  -Body ([System.Text.Encoding]::UTF8.GetBytes($body))
[System.IO.File]::WriteAllText("$PWD\meu_script.obf.lua", $resp.data.output)
"Cota restante: $($resp.data.quota.remaining)"
```

- `Get-Content -Raw -Encoding UTF8` lê o arquivo inteiro como UTF-8.
- O corpo vai como bytes UTF-8, para os acentos não quebrarem.
- O resultado é salvo em `meu_script.obf.lua`.

Para conferir o SHA-256 do arquivo salvo:

```shell
Get-FileHash .\meu_script.obf.lua
```

Compare com `output_sha256` do resultado. Veja [Jobs](/obfuscator/api/category/jobs). No Linux ou macOS, use a [receita de curl](/obfuscator/recipes/curl).
