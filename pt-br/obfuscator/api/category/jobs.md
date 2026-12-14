---
title: "Jobs"
description: "Criar um job, consultar um job e baixar o resultado."
order: 10
---

## Endpoints

---

### Criar um job

```txt
POST /obf/v1/jobs   [obf.write]
```
Ofusca um script e devolve o resultado na mesma resposta. Cobra da cota ou do crédito avulso.

| Opção | Tipo | Descrição | Padrão |
|---|---|---|---|
| `source` | string | O código Luau, não vazio. Até 512 000 bytes em UTF-8 (valor atual, em teste). | Obrigatório |
| `preset` | string | `minimum`, `balanced`, `strong` ou `maximum`. Veja [Preset](/obfuscator/api/enum/preset). | Obrigatório |
| `seed` | inteiro | Inteiro maior ou igual a 0. O mesmo `source`, preset e `seed` dão o mesmo resultado. | Resultado diferente a cada vez |
| `minify` | booleano | `true` gera o resultado compacto. `false` gera um texto com quebras de linha. A proteção é a mesma. | `true` |

Resposta: `201 Created`.

| Chave | Descrição |
|---|---|
| `job_id` | O identificador do job. Guarde para consultar depois. |
| `status` | Sempre `completed` numa resposta de sucesso. |
| `charge` | O que foi cobrado: `runs` (da cota, 0, 1 ou 2) e `cents` (do crédito avulso). |
| `balance_cents` | Crédito avulso depois desta cobrança, em centavos. |
| `quota` | A cota mensal. Veja [Cota](/obfuscator/api/object/quota). |
| `output` | O script ofuscado. |
| `report` | Resumo do que o ofuscador aplicou. |
| `engine_version` | Versão do ofuscador que gerou o resultado. |

| Status | Código | Quando |
|---|---|---|
| `400` | sem code | Corpo inválido: falta `source`, preset desconhecido, `seed` negativa ou `minify` não booleano. Nada cobrado. |
| `402` | `AW402` | Sem cota e sem crédito suficiente. Nada cobrado. |
| `403` | `AW403` | Preset acima do seu plano e sem crédito avulso. Nada cobrado. |
| `413` | sem code | Script acima de 500 KB. Nada cobrado. |
| `413` | sem code | Resultado acima de 4 MB. Cobrança devolvida. |
| `422` | sem code | Erro de sintaxe no seu código. Cobrança devolvida. |
| `429` | `AW429` | Já há 2 jobs seus em andamento. Nada cobrado. |
| `502` | sem code | Resposta inesperada do ofuscador. Cobrança devolvida. |
| `503` | sem code | Ofuscador ocupado ou fora do ar. Cobrança devolvida. |
| `503` | sem code | O job não pôde ser fechado (raro). A cobrança volta sozinha em até 3 minutos. |
| `504` | sem code | A ofuscação demorou demais. Cobrança devolvida. |

Também valem os erros de autenticação: `401`, `403` com `42501` e `429` com `53400`. Veja [ErrorCode](/obfuscator/api/enum/error-code).

```shell
curl -X POST "https://api.anotherware.net/obf/v1/jobs" \
  -H "Authorization: Bearer $AW_KEY" \
  -H "Content-Type: application/json" \
  -d '{"source": "print(\"oi\")", "preset": "strong", "seed": 7}'
```

```json output Resposta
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

Um erro de sintaxe responde `422`:

```json
{
  "error": "falha ao analisar o Luau: error occurred while creating ast: unexpected token `(`. (starting from line 3, character 8 and ending on line 3, character 9)\nadditional information: expected `)` to close function call",
  "job_id": "1f2e3d4c-5b6a-4978-8a9b-0c1d2e3f4a5b",
  "status": "failed",
  "refunded": true
}
```

---

### Consultar um job

```txt
GET /obf/v1/jobs/ID   [obf.read]
```
Devolve o estado e os dados de um job seu, por exemplo quando a conexão caiu antes de a resposta do `POST` chegar. Não cobra.

| Opção | Tipo | Descrição | Padrão |
|---|---|---|---|
| `ID` | string | O identificador do job, no caminho. Você só enxerga jobs da sua própria conta. | Obrigatório |

Resposta: `200 OK`. `data` é um [Job](/obfuscator/api/object/job).

| Chave | Descrição |
|---|---|
| `id`, `status`, `preset` | Identificador, estado e preset do job. |
| `charge`, `input_bytes`, `output_bytes` | O que foi cobrado e os tamanhos do script e do resultado. |
| `report`, `engine_version`, `error` | Resumo da ofuscação, versão do ofuscador e motivo da falha. |
| `duration_ms`, `created_at`, `finished_at`, `expires_at`, `result_available` | Tempos, validade do resultado e se ele ainda pode ser baixado. |

| Status | Código | Quando |
|---|---|---|
| `400` | `22023` | `unknown job`: o job não existe ou é de outra conta. |

```shell
curl "https://api.anotherware.net/obf/v1/jobs/8c1e2f4a-6b3d-4e5f-9a7b-1c2d3e4f5a6b" \
  -H "Authorization: Bearer $AW_KEY"
```

```json output Resposta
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

### Baixar o resultado

```txt
GET /obf/v1/jobs/ID/result   [obf.read]
```
Devolve o script ofuscado de um job terminado. O resultado fica disponível por 24 horas depois que o job termina (valor atual, em teste). Não cobra.

| Opção | Tipo | Descrição | Padrão |
|---|---|---|---|
| `ID` | string | O identificador do job, no caminho. | Obrigatório |

Resposta: `200 OK`.

| Chave | Descrição |
|---|---|
| `id` | O identificador do job. |
| `output` | O script ofuscado. |
| `output_sha256` | SHA-256 do resultado, em hexadecimal. Compare com o arquivo salvo, ignorando maiúsculas e minúsculas. |
| `engine_version` | Versão do ofuscador. |
| `expires_at` | Até quando o resultado pode ser baixado. |

| Status | Código | Quando |
|---|---|---|
| `400` | `22023` | `result not available`: o job não terminou, falhou, é de outra conta ou já passou das 24 horas. Ofusque de novo. |

```shell
curl "https://api.anotherware.net/obf/v1/jobs/8c1e2f4a-6b3d-4e5f-9a7b-1c2d3e4f5a6b/result" \
  -H "Authorization: Bearer $AW_KEY"
```

```json output Resposta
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
