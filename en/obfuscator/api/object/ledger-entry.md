---
title: "LedgerEntry"
description: "One movement of the ledger, in GET /obf/v1/usage."
order: 30
---

# Object: LedgerEntry

Each item of `data.ledger` in [Get usage](/obfuscator/api/category/usage). A job that failed appears twice: the charge (`quota` or `debit`) and the refund (`refund`).

## Fields

---

```txt
string kind
```
The type of movement. See the table below.

```txt
integer delta_cents
```
Change in the prepaid credit, in cents. Negative means spent.

```txt
integer delta_runs
```
Change in the used quota. Positive means spent from the quota; negative means returned.

```txt
integer balance_after
```
Prepaid credit after the movement, in cents.

```txt
integer runs_after
```
Used quota after the movement.

```txt
string reason
```
The reason, as text.

```txt
string | null job_id
```
The related job, if any.

```txt
string | null run_id
```
Tied to obfuscations made on the website. In API calls it is `null`.

```txt
date created_at
```
When it happened.

## Kinds

| `kind` | What it was |
|---|---|
| `quota` | An obfuscation paid from the quota (`delta_runs` positive). |
| `debit` | An obfuscation paid from the credit (`delta_cents` negative). |
| `refund` | Refund of a failed obfuscation (`delta_cents` positive or `delta_runs` negative). |
| `adjust` | Credit added or corrected by the team. |

## Example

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
