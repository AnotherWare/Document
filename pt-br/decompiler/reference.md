---
title: "Referência"
description: "O endereço, os erros e os limites da API do decompilador."
order: 20
---

## Endereço

`POST https://api.anotherware.net/v1/decompile`

| `Content-Type` | Corpo |
|---|---|
| `application/json` | `{ "script": "BASE64" }` |
| `text/plain` | `BASE64` |

Quando dá certo, a resposta é `200`, com o código em texto puro. Lê bytecode Luau da versão 3 à 14.

## Erros

```json
{ "error": "invalid_bytecode", "message": "this is not Luau bytecode, or it is damaged" }
```

Decida pelo status e por `error`, não pelo texto de `message`.

| Status | `error` | O que fazer |
|---|---|---|
| `400` | `invalid_request`, `invalid_base64` | Corrija o corpo. |
| `404`, `405` | `not_found`, `method_not_allowed` | Confira o endereço e use `POST`. |
| `408` | `body_too_slow` | Envie de novo. |
| `413` | `too_large` | O script passa do limite de tamanho. |
| `422` | `invalid_bytecode`, `unsupported_version` | Confira se você enviou o bytecode, e não o código-fonte. |
| `422` | `too_slow`, `too_complex` | Este script passa do limite de tempo ou de memória. |
| `429` | `too_many_requests` | Espere os segundos de `Retry-After` e tente de novo. |
| `500` | `internal` | O decompilador falhou neste script. Fale com o suporte. |
| `503` | `busy` | Espere os segundos de `Retry-After` e tente de novo. |

## Limites

A API é pública. Os limites contam por endereço IP.

| Limite | Valor atual, em teste |
|---|---|
| Pedidos por minuto | 500 |
| Pedidos ao mesmo tempo | 8 |
| Tamanho de um pedido | 4 MB |
| Tempo por script | 10 segundos |
