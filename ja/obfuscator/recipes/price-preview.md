---
title: "料金プレビュー"
description: "送信前に、次の送信にかかる料金を計算します。"
order: 60
---

`GET /obf/v1/usage` のレスポンスを使えば、次の送信にかかる料金を正確に計算できます。[Usage](/obfuscator/api/category/usage) を参照してください。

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

使用例:

```js
const r = await fetch("https://api.anotherware.net/obf/v1/usage", {
  headers: { Authorization: `Bearer ${process.env.AW_KEY}` },
});
const usage = (await r.json()).data;
console.log(predictedPrice(usage, "strong", 8 * 1024));
// { runs: 1, cents: 0, via: "quota" }  (if there is still quota)
```

この計算は、実際の課金の流れに沿っています。

1. プリセットが対象で、クォータが十分に残っていれば、クォータから差し引きます。
2. クレジット: プリセットの料金に、サイズ料金（50 KB に達するごと（切り捨て）に US$ 0.05）を加えた額です。
3. 拒否: `402` または `403`。

詳しいルールは[課金](/obfuscator/getting-started/billing)にあります。
