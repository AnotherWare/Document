---
title: "Erro"
description: "O formato de uma resposta de erro."
order: 50
---

# Objeto: Erro

O corpo de toda resposta de erro. Erros que acontecem depois da cobrança também trazem `job_id`, `status` e, quando o valor já voltou, `refunded`. Veja [ErrorCode](/obfuscator/api/enum/error-code).

## Campos

---

```txt
string error
```
Mensagem legível. Ela pode mudar: não dependa do texto.

```txt
string code
```
Código estável, quando existe. Alguns erros não têm `code`.

```txt
string hint
```
Uma dica, presente em alguns erros, por exemplo quando a chave está ausente.

```txt
string job_id
```
O job, nos erros que acontecem depois da cobrança.

```txt
string status
```
`failed`, nos erros que trazem `job_id`.

```txt
boolean refunded
```
`true` quando a cobrança já voltou.

## Exemplo

```json
{
  "error": "o motor não respondeu a tempo",
  "job_id": "8c1e2f4a-6b3d-4e5f-9a7b-1c2d3e4f5a6b",
  "status": "failed",
  "refunded": true
}
```
