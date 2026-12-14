---
title: "Aviso de cota"
description: "Avise quando a cota do mês estiver acabando, usando uma chave só de leitura."
order: 50
---

```shell
restante=$(curl -s "https://api.anotherware.net/obf/v1/usage" -H "Authorization: Bearer $AW_KEY" \
  | jq '.data.quota.remaining')
if [ "$restante" != "null" ] && [ "$restante" -lt 5 ]; then
  echo "Atenção: só restam $restante ofuscações neste mês."
fi
```

- `quota.remaining` é quanto falta da cota. `null` significa ilimitado.
- O script avisa quando restam menos de 5.

Para isso, uma chave só com `obf.read` basta. Se ela vazar, ninguém consegue gastar a sua cota. Veja [Autenticação](/obfuscator/getting-started/authentication) e [Cota](/obfuscator/api/object/quota).
