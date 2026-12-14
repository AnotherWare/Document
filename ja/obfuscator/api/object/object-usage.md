---
title: "Usage"
description: "GET /obf/v1/usage が返すデータです。"
order: 40
---

# Object: Usage

[使用状況の取得](/obfuscator/api/category/usage)の `data` です。

## Fields

---

```txt
integer balance_cents
```
プリペイドクレジット（セント単位）です。

```txt
object quota
```
当月のクォータです。詳しくは[Quota](/obfuscator/api/object/quota)を参照してください。

```txt
string bonus_plan
```
月間ボーナスを付与するプランです（ある場合）。

```txt
string | null obf_plan
```
難読化サブスクリプションです。`basico`、`medio`、`top`、または `null` です。

```txt
object prices
```
プリセットごとのキーを持ち、それぞれに `quota_runs`（クォータからの消費）と `cents`（クレジットでの価格）が含まれます。詳しくは[Preset](/obfuscator/api/enum/preset)を参照してください。

```txt
integer size_fee_cents_per_50kb
```
50 KBごとのサイズ料金です。クレジットでの支払い時のみ加算されます。

```txt
array obf_plans
```
利用可能な難読化プランです。それぞれに `key`、`name`、`monthly_runs`、`max_preset` が含まれます。

```txt
array ledger
```
直近50件の増減記録です（新しい順）。各項目は[LedgerEntry](/obfuscator/api/object/ledger-entry)です。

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
