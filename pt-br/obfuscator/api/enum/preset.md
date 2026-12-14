---
title: "Preset"
description: "Os quatro níveis de proteção, com o gasto de cota e o preço no crédito."
order: 10
---

# Enum: Preset

A opção `preset` de [Criar um job](/obfuscator/api/category/jobs). Uma execução com o mesmo `source`, preset e `seed` dá o mesmo resultado, em todos os presets.

## Valores

---

| Valor | Gasto da cota | Preço no crédito | Uso |
|---|---|---|---|
| `minimum` | 1 | US$ 0,05 (`5` centavos) | Testes e scripts simples. |
| `balanced` | 1 | US$ 0,10 (`10` centavos) | Textos que não podem ficar expostos. |
| `strong` | 1 | US$ 0,20 (`20` centavos) | O recomendado para scripts que você vende. |
| `maximum` | 2 | US$ 0,50 (`50` centavos) | O seu código mais valioso. |

- A cota cobre presets até `quota.max_preset`. O crédito avulso paga qualquer preset.
- A taxa de tamanho sai só do crédito, a cada 50 KB completos. Veja [Uso](/obfuscator/api/object/object-usage).
- Um valor desconhecido responde `400`. Veja [ErrorCode](/obfuscator/api/enum/error-code).

```json
{ "source": "print('oi')", "preset": "strong" }
```
