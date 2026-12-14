---
title: "ErrorCode"
description: "Todos os status HTTP e códigos da API, com o que fazer."
order: 30
---

# Enum: ErrorCode

Decida pelo status e pelo `code`, não pelo texto de `error`. O formato do corpo está em [Erro](/obfuscator/api/object/error).

## Valores

---

| Status | Código | Significado | Cobrado | O que fazer |
|---|---|---|---|---|
| `400` | sem code | Corpo do `POST` inválido: falta `source`, preset desconhecido, `seed` negativa ou `minify` não booleano. | Não | Corrija o pedido. Não repita sem mudar nada. |
| `400` | `22023` | `unknown job`: o job não existe ou é de outra conta. | Não se aplica | Confira o id. |
| `400` | `22023` | `result not available`: o job não terminou, falhou, é de outra conta ou já passou das 24 horas. | Não se aplica | Ofusque de novo. |
| `401` | sem code | `chave ausente`: sem cabeçalho `Authorization`. | Não se aplica | Envie `Authorization: Bearer awo_...`. |
| `401` | `28000` | `invalid credential`: chave errada, revogada ou vencida. | Não se aplica | Crie ou regenere a chave. Repetir com a mesma chave não adianta. |
| `402` | `AW402` | `insufficient credits`: sem cota e sem crédito suficiente. | Não | Espere a cota renovar (primeiro dia do mês, UTC), coloque crédito ou suba de plano. |
| `403` | `42501` | `missing scope obf.write`: a chave não tem o escopo. | Não se aplica | Crie uma chave com o escopo. |
| `403` | `AW403` | `preset not in plan`: preset acima do plano e sem crédito. | Não | Use um preset coberto por `quota.max_preset` ou coloque crédito. |
| `404` | sem code | `rota não encontrada`: rota ou método que não existe. | Não se aplica | Confira a URL. |
| `404` | sem code | `versão desconhecida`: versão diferente de `v1`. | Não se aplica | Use `/obf/v1`. |
| `413` | sem code | `script acima de 500 KB`: script acima de 512 000 bytes (valor atual, em teste). | Não | Divida o script. |
| `413` | sem code | `output_too_large`: resultado acima de 4 096 000 bytes (valor atual, em teste). | Devolvido | Use um preset mais leve ou divida o script. |
| `422` | sem code | Erro de sintaxe no seu código. A mensagem diz a linha e o caractere. | Devolvido | Corrija o código e envie de novo. |
| `429` | `53400` | `rate limit exceeded`: limite por minuto da chave. | Não se aplica | Espere o minuto do relógio virar. |
| `429` | `AW429` | `too many jobs in progress`: 2 jobs seus em andamento (valor atual, em teste). | Não | Espere um terminar. Envie os arquivos um por vez. |
| `500` | sem code | Erro inesperado, sem texto fixo. | Não se aplica | Tente de novo. Se repetir, fale com o suporte e informe o `job_id`, se houver. Confira o extrato. |
| `502` | sem code | `motor indisponível`: resposta inesperada do ofuscador. | Devolvido | Tente de novo. |
| `503` | sem code | `motor indisponível`: ofuscador ocupado ou fora do ar. | Devolvido | Tente de novo em alguns segundos. |
| `503` | sem code | `não foi possível fechar o job`: falha ao fechar o job (raro). | Volta em até 3 minutos | Espere 3 minutos e consulte o job. Não envie o `POST` de novo na hora. |
| `504` | sem code | `o motor não respondeu a tempo`: a ofuscação demorou mais de 55 segundos (valor atual, em teste). | Devolvido | Use um preset mais leve ou um script menor. |

- Erros depois da cobrança também trazem `job_id`, `status: "failed"` e, quando o valor já voltou, `refunded: true`.
- Em `502`, `503` e `504`, tente de novo esperando 1 s, 2 s e 4 s, e pare depois de 4 tentativas.
- Um `503` que tem `job_id` e não tem `refunded` é a falha de fechamento: não envie o `POST` de novo antes dos 3 minutos, para não pagar duas vezes.
- Não repita `400`, `401`, `402`, `403`, `404`, `413` e `422` sem mudar algo.

```json
{ "error": "preset not in plan", "code": "AW403" }
```

Veja também [Erros e novas tentativas](/obfuscator/getting-started/errors-and-retries).
