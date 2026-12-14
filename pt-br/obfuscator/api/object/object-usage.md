---
title: "Uso"
description: "Os dados devolvidos por GET /obf/v1/usage."
order: 40
---

# Objeto: Uso

O `data` de [Consultar o uso](/obfuscator/api/category/usage).

## Campos

---

```txt
integer balance_cents
```
Crédito avulso, em centavos.

```txt
object quota
```
A cota do mês. Veja [Cota](/obfuscator/api/object/quota).

```txt
string bonus_plan
```
Seu plano que dá o bônus mensal, se houver.

```txt
string | null obf_plan
```
Sua assinatura do ofuscador: `basico`, `medio`, `top` ou `null`.

```txt
object prices
```
Uma chave por preset, cada uma com `quota_runs` (gasto da cota) e `cents` (preço no crédito). Veja [Preset](/obfuscator/api/enum/preset).

```txt
integer size_fee_cents_per_50kb
```
Taxa de tamanho a cada 50 KB completos, só no crédito.

```txt
array obf_plans
```
Os planos do ofuscador disponíveis, cada um com `key`, `name`, `monthly_runs` e `max_preset`.

```txt
array ledger
```
Os últimos 50 movimentos, do mais novo para o mais antigo. Cada item é um [LedgerEntry](/obfuscator/api/object/ledger-entry).

## Exemplo

```json
{
  "balance_cents": 1480,
  "quota": {
    "allowance": 30,
    "used": 30,
    "remaining": 0,
    "max_preset": "strong",
    "resets_at": "2027-01-01T00:00:00"
  },
  "bonus_plan": "starter",
  "obf_plan": "basico",
  "prices": {
    "minimum":  { "quota_runs": 1, "cents": 5 },
    "balanced": { "quota_runs": 1, "cents": 10 },
    "strong":   { "quota_runs": 1, "cents": 20 },
    "maximum":  { "quota_runs": 2, "cents": 50 }
  },
  "size_fee_cents_per_50kb": 5,
  "obf_plans": [
    { "key": "basico", "name": "Básico", "monthly_runs": 25,  "max_preset": "strong" },
    { "key": "medio",  "name": "Médio",  "monthly_runs": 65,  "max_preset": "maximum" },
    { "key": "top",    "name": "Top",    "monthly_runs": 200, "max_preset": "maximum" }
  ],
  "ledger": [
    { "kind": "debit", "delta_cents": -20, "delta_runs": 0, "balance_after": 1480, "runs_after": 30,
      "reason": "API ofuscação strong", "job_id": "b7c6…", "run_id": null, "created_at": "2026-12-10T19:40:02+00:00" }
  ]
}
```
