---
title: "Price preview"
description: "Work out what the next send will cost, before sending."
order: 60
---

With the response of `GET /obf/v1/usage` you can work out exactly what the next send will cost. See [Usage](/obfuscator/api/category/usage).

```js
const ORDER = ["minimum", "balanced", "strong", "maximum"];

function predictedPrice(usage, preset, bytes) {
  const p = usage.prices[preset];
  const q = usage.quota;
  const unlimited = q.allowance === null;
  const presetCovered = q.max_preset !== null && ORDER.indexOf(preset) <= ORDER.indexOf(q.max_preset);
  if (unlimited) return { runs: 0, cents: 0, via: "unlimited" };
  if (presetCovered && q.used + p.quota_runs <= q.allowance) return { runs: p.quota_runs, cents: 0, via: "quota" };
  const cents = p.cents + Math.floor(bytes / 51200) * usage.size_fee_cents_per_50kb;
  if (usage.balance_cents >= cents) return { runs: 0, cents, via: "credit" };
  // 403: the quota would have room, but this preset is above the plan; in the other cases, 402
  const quotaWouldCover = q.max_preset !== null && q.used + p.quota_runs <= q.allowance;
  return { refused: !presetCovered && quotaWouldCover ? 403 : 402 };
}
```

Example:

```js
const r = await fetch("https://api.anotherware.net/obf/v1/usage", {
  headers: { Authorization: `Bearer ${process.env.AW_KEY}` },
});
const usage = (await r.json()).data;
console.log(predictedPrice(usage, "strong", 8 * 1024));
// { runs: 1, cents: 0, via: "quota" }  (if there is still quota)
```

The calculation follows the charge:

1. Quota, if the preset is covered and enough quota is left.
2. Credit: the preset price plus the size fee (US$ 0.05 for every full 50 KB).
3. Refusal: `402` or `403`.

The full rule is in [Billing](/obfuscator/getting-started/billing).
