---
title: "Cota"
description: "A cota mensal, devolvida em POST /jobs e GET /usage."
order: 20
---

# Objeto: Cota

Aparece em `data.quota`, na criação de um job e em [Consultar o uso](/obfuscator/api/category/usage). Uma conta sem assinatura nem bônus recebe `max_preset: null`: tudo sai do crédito avulso.

## Campos

---

```txt
integer | null allowance
```
Total de ofuscações do mês. `null` significa ilimitado.

```txt
integer used
```
Quanto você já usou neste mês.

```txt
integer | null remaining
```
Quanto falta. `null` significa ilimitado.

```txt
string | null max_preset
```
O preset mais forte que a cota cobre. `null` significa que a cota não cobre nenhum. Veja [Preset](/obfuscator/api/enum/preset).

```txt
date resets_at
```
Quando a cota zera: o primeiro dia do mês, à meia-noite UTC.

## Exemplo

```json
{
  "allowance": 25,
  "used": 24,
  "remaining": 1,
  "max_preset": "strong",
  "resets_at": "2027-01-01T00:00:00"
}
```

Falta 1 ofuscação. Um `maximum` (que gasta 2) sairia do crédito avulso, se houver.
