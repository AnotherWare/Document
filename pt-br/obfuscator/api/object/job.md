---
title: "Job"
description: "O job devolvido por GET /obf/v1/jobs/ID."
order: 10
---

# Objeto: Job

O `data` de [Consultar um job](/obfuscator/api/category/jobs). O código original não é guardado: só o SHA-256 e o tamanho.

## Campos

---

```txt
string id
```
O identificador do job.

```txt
string status
```
`processing`, `completed` ou `failed`. Veja [JobStatus](/obfuscator/api/enum/job-status).

```txt
string preset
```
O preset usado. Veja [Preset](/obfuscator/api/enum/preset).

```txt
object charge
```
O que foi cobrado: `runs` (da cota) e `cents` (do crédito). Num job `failed`, o valor já voltou e o extrato mostra a devolução.

```txt
integer input_bytes
```
Tamanho do script enviado.

```txt
integer output_bytes
```
Tamanho do resultado.

```txt
object report
```
Resumo do que o ofuscador aplicou.

```txt
string engine_version
```
Versão do ofuscador.

```txt
string | null error
```
O motivo da falha, quando `failed`. Por exemplo, `timeout` para um job que ficou preso.

```txt
integer duration_ms
```
Quanto tempo a ofuscação levou, em milissegundos.

```txt
date created_at
```
Quando o job foi criado.

```txt
date finished_at
```
Quando o job terminou.

```txt
date expires_at
```
Até quando o resultado pode ser baixado.

```txt
boolean result_available
```
`true` se ainda dá para baixar o resultado.

## Exemplo

```json
{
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
```
