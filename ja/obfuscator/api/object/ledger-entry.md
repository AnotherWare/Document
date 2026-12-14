---
title: "LedgerEntry"
description: "GET /obf/v1/usage に含まれる、台帳の1件の増減記録です。"
order: 30
---

# Object: LedgerEntry

[使用状況の取得](/obfuscator/api/category/usage)の `data.ledger` の各項目です。失敗したジョブは2回記録されます。課金（`quota` または `debit`）と、返金（`refund`）です。

## Fields

---

```txt
string kind
```
増減の種類です。下の表を参照してください。

```txt
integer delta_cents
```
プリペイドクレジットの増減（セント単位）です。負の値は消費を表します。

```txt
integer delta_runs
```
使用済みクォータの増減です。正の値はクォータからの消費、負の値は返却を表します。

```txt
integer balance_after
```
この増減後のプリペイドクレジット（セント単位）です。

```txt
integer runs_after
```
この増減後の使用済みクォータです。

```txt
string reason
```
理由を示すテキストです。

```txt
string | null job_id
```
関連するジョブです（ある場合）。

```txt
string | null run_id
```
ウェブサイト上で行った難読化に紐づきます。API呼び出しでは `null` です。

```txt
date created_at
```
発生した日時です。

## Kinds

| `kind` | 内容 |
|---|---|
| `quota` | クォータで支払った難読化です（`delta_runs` が正の値）。 |
| `debit` | クレジットで支払った難読化です（`delta_cents` が負の値）。 |
| `refund` | 失敗した難読化の返金です（`delta_cents` が正の値、または `delta_runs` が負の値）。 |
| `adjust` | チームがクレジットを追加または修正したものです。 |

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
