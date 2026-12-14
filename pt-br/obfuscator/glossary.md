---
title: "Glossário"
description: "Os termos usados na documentação da API do ofuscador."
order: 80
---

| Termo | Significado |
|---|---|
| Chave (`awo_...`) | O token que identifica você na API. Aparece uma vez só. |
| Escopo | Permissão de uma chave: `obf.read` ou `obf.write`. |
| Job | Uma ofuscação. Tem um `id`, um `status` e, quando dá certo, um resultado por 24 horas. |
| Preset | O nível de proteção: `minimum`, `balanced`, `strong` ou `maximum`. |
| Cota | Número de ofuscações por mês que vem das suas assinaturas. |
| Bônus mensal | Ofuscações extras que assinantes de outros planos AnotherWare (Inicial 5, Pro 10, Elite 20) ganham por mês. |
| Crédito avulso | Dinheiro na conta, em centavos de dólar, que paga qualquer ofuscação. |
| Taxa de tamanho | US$ 0,05 a cada 50 KB completos, cobrada só no crédito avulso. |
| Devolução (refund) | A cobrança que volta quando uma ofuscação falha. |
| Extrato (ledger) | A lista dos seus movimentos: cobranças, devoluções e créditos. |
| Seed | Número que torna o resultado repetível. |
| SHA-256 | Resumo de um texto, usado para conferir que um arquivo não mudou. |

Por exemplo, `balance_cents: 1500` quer dizer US$ 15,00 de crédito avulso.

Veja [Começando](/obfuscator/getting-started) e as [Perguntas frequentes](/obfuscator/faq).
