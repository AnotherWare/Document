---
title: "Usage"
description: "The data returned by GET /obf/v1/usage."
order: 40
---

# Object: Usage

The `data` of [Get usage](/obfuscator/api/category/usage).

## Fields

---

```txt
integer balance_cents
```
Prepaid credit, in cents.

```txt
object quota
```
The quota of the month. See [Quota](/obfuscator/api/object/quota).

```txt
string bonus_plan
```
Your plan that gives the monthly bonus, if any.

```txt
string | null obf_plan
```
Your obfuscator subscription: `basico`, `medio`, `top` or `null`.

```txt
object prices
```
One key per preset, each with `quota_runs` (spent from the quota) and `cents` (price in credit). See [Preset](/obfuscator/api/enum/preset).

```txt
integer size_fee_cents_per_50kb
```
Size fee for each full 50 KB, charged on credit only.

```txt
array obf_plans
```
The obfuscator plans available, each with `key`, `name`, `monthly_runs` and `max_preset`.

```txt
array ledger
```
The last 50 movements, newest first. Each item is a [LedgerEntry](/obfuscator/api/object/ledger-entry).

## Example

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
