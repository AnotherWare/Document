---
title: "Glossary"
description: "The terms used in the obfuscator API documentation."
order: 80
---

| Term | Meaning |
|---|---|
| Key (`awo_...`) | The token that identifies you on the API. Shown only once. |
| Scope | A key permission: `obf.read` or `obf.write`. |
| Job | One obfuscation. It has an `id`, a `status` and, on success, a result for 24 hours. |
| Preset | The protection level: `minimum`, `balanced`, `strong` or `maximum`. |
| Quota | The number of obfuscations per month that comes from your subscriptions. |
| Monthly bonus | Extra obfuscations that subscribers of other AnotherWare plans (Starter 5, Pro 10, Elite 20) get each month. |
| Standalone credit | Money on the account, in US cents, that pays for any obfuscation. |
| Size fee | US$ 0.05 for every full 50 KB, charged only on standalone credit. |
| Refund | The charge that comes back when an obfuscation fails. |
| Ledger | The list of your movements: charges, refunds and credits. |
| Seed | A number that makes the result repeatable. |
| SHA-256 | A digest of a text, used to check that a file has not changed. |

For example, `balance_cents: 1500` means US$ 15.00 of standalone credit.

See [Getting started](/obfuscator/getting-started) and the [FAQ](/obfuscator/faq).
