---
title: "JobStatus"
description: "Os estados de um job, do POST até o resultado ser apagado."
order: 20
---

# Enum: JobStatus

O campo `status` de um [Job](/obfuscator/api/object/job).

## Valores

---

| Valor | Significado |
|---|---|
| `processing` | O ofuscador está trabalhando. Normalmente dura alguns segundos. |
| `completed` | Pronto. O resultado pode ser baixado por 24 horas. |
| `failed` | Falhou. A cobrança já voltou, ou volta em até 3 minutos. |

```txt
POST /jobs --> processing --> completed --(24 h)--> resultado apagado
                          \-> failed (cobrança devolvida)
```

- Um job fica em `processing` só enquanto o ofuscador trabalha.
- Um job preso por mais de 3 minutos vira `failed` com `error: "timeout"` na próxima consulta (ou na próxima chamada a `POST /obf/v1/jobs`), e a cobrança volta.
- Depois de 24 horas, o resultado é apagado. Os dados do job continuam consultáveis, com `result_available: false`.
- A resposta do `POST` já traz o job pronto. Só consulte o job se perdeu a resposta.

Os tempos são valores atuais, em teste.

```json
{ "id": "8c1e2f4a-6b3d-4e5f-9a7b-1c2d3e4f5a6b", "status": "failed", "preset": "strong", "error": "timeout", "result_available": false }
```
