---
title: "LedgerEntry"
description: "Um movimento do extrato, em GET /obf/v1/usage."
order: 30
---

# Objeto: LedgerEntry

Cada item de `data.ledger` em [Consultar o uso](/obfuscator/api/category/usage). Um job que falhou aparece duas vezes: a cobrança (`quota` ou `debit`) e a devolução (`refund`).

## Campos

---

```txt
string kind
```
O tipo de movimento. Veja a tabela abaixo.

```txt
integer delta_cents
```
Mudança no crédito avulso, em centavos. Negativo significa gastou.

```txt
integer delta_runs
```
Mudança na cota usada. Positivo significa gastou da cota; negativo significa devolveu.

```txt
integer balance_after
```
Crédito avulso depois do movimento, em centavos.

```txt
integer runs_after
```
Cota usada depois do movimento.

```txt
string reason
```
O motivo, em texto.

```txt
string | null job_id
```
O job relacionado, se houver.

```txt
string | null run_id
```
Ligado às ofuscações feitas pelo site. Nas chamadas da API, fica `null`.

```txt
date created_at
```
Quando aconteceu.

## Tipos

| `kind` | O que foi |
|---|---|
| `quota` | Ofuscação paga com a cota (`delta_runs` positivo). |
| `debit` | Ofuscação paga com crédito (`delta_cents` negativo). |
| `refund` | Devolução de uma ofuscação que falhou (`delta_cents` positivo ou `delta_runs` negativo). |
| `adjust` | Crédito colocado ou corrigido pela equipe. |

## Exemplo

```json
{
  "kind": "debit",
  "delta_cents": -20,
  "delta_runs": 0,
  "balance_after": 1480,
  "runs_after": 30,
  "reason": "API ofuscação strong",
  "job_id": "b7c6…",
  "run_id": null,
  "created_at": "2026-12-10T19:40:02+00:00"
}
```
