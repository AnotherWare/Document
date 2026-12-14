---
title: "Prever o preço"
description: "Calcule o que o próximo envio vai custar, antes de enviar."
order: 60
---

Com a resposta de `GET /obf/v1/usage`, você calcula exatamente o que o próximo envio vai custar. Veja [Uso](/obfuscator/api/category/usage).

```js
const ORDEM = ["minimum", "balanced", "strong", "maximum"];

function precoPrevisto(usage, preset, bytes) {
  const p = usage.prices[preset];
  const q = usage.quota;
  const ilimitado = q.allowance === null;
  const presetCoberto = q.max_preset !== null && ORDEM.indexOf(preset) <= ORDEM.indexOf(q.max_preset);
  if (ilimitado) return { runs: 0, cents: 0, via: "ilimitado" };
  if (presetCoberto && q.used + p.quota_runs <= q.allowance) return { runs: p.quota_runs, cents: 0, via: "cota" };
  const cents = p.cents + Math.floor(bytes / 51200) * usage.size_fee_cents_per_50kb;
  if (usage.balance_cents >= cents) return { runs: 0, cents, via: "crédito" };
  // 403: a cota teria espaço, mas este preset passa do plano; nos outros casos, 402
  const cotaCobriria = q.max_preset !== null && q.used + p.quota_runs <= q.allowance;
  return { recusa: !presetCoberto && cotaCobriria ? 403 : 402 };
}
```

Exemplo:

```js
const r = await fetch("https://api.anotherware.net/obf/v1/usage", {
  headers: { Authorization: `Bearer ${process.env.AW_KEY}` },
});
const usage = (await r.json()).data;
console.log(precoPrevisto(usage, "strong", 8 * 1024));
// { runs: 1, cents: 0, via: "cota" }  (se ainda houver cota)
```

O cálculo segue a cobrança:

1. Cota, se o preset é coberto e sobra cota suficiente.
2. Crédito: preço do preset mais a taxa de tamanho (US$ 0,05 a cada 50 KB completos).
3. Recusa: `402` ou `403`.

A regra completa está em [Cobrança](/obfuscator/getting-started/billing).
