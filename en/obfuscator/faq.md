---
title: "FAQ"
description: "Short answers to the most common questions."
order: 70
---

**Do you run my code?**
No. The obfuscator only reads and transforms the text. It never runs your script.

**Do you store my code?**
The original code is not stored: we keep only its SHA-256 digest and its size. The result is available for 24 hours and then deleted.

**Does the obfuscated script work like the original?**
Yes. It does the same thing and shows errors on the same lines. It gets larger and, in very heavy loops, slower.

**Can I format or edit the obfuscated script?**
No. It checks itself and refuses to run if changed, including by automatic formatters. To change something, edit the original and obfuscate again.

**Does sending the same code again charge again?**
Yes. Each `POST /obf/v1/jobs` is a new obfuscation and is charged. If you only lost the response, get the result back with `GET /obf/v1/jobs/ID/result`. See [Errors and retries](/obfuscator/getting-started/errors-and-retries).

**Does the quota carry over to the next month?**
No. The quota resets every month. Standalone credit does not expire.

**Why does `maximum` spend 2 quota?**
It builds four different interpreters in the same script and takes more work to produce.

**I was charged for an obfuscation that failed. Now what?**
Every failure refunds the charge: at once, or within 3 minutes if the job gets stuck. Check the `ledger` in `GET /obf/v1/usage`; the refund shows as `refund`. If it does not, contact support and give the `job_id`.

**Can I call the API straight from the browser?**
Not recommended: the key would be exposed. Call it from your server.

**How many keys can I have?**
Up to 20 active per account (current value, in testing). Revoked keys do not count.

**Is there a webhook or a queue?**
No. The call obfuscates right away and returns the result in the same response.

See [Billing](/obfuscator/getting-started/billing), [Errors and retries](/obfuscator/getting-started/errors-and-retries) and the [Glossary](/obfuscator/glossary).
