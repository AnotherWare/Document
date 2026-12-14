---
title: "クォータアラート"
description: "読み取り専用のキーを使い、月間クォータが残りわずかになったら警告します。"
order: 50
---

```shell
left=$(curl -s "https://api.anotherware.net/obf/v1/usage" -H "Authorization: Bearer $AW_KEY" \
  | jq '.data.quota.remaining')
if [ "$left" != "null" ] && [ "$left" -lt 5 ]; then
  echo "Warning: only $left obfuscations left this month."
fi
```

- `quota.remaining` はクォータの残量です。`null` は無制限を意味します。
- このスクリプトは、残りが 5 回未満になると警告します。

これには、`obf.read` のみを持つキーで十分です。このキーが漏えいしても、第三者がクォータを消費することはできません。[認証](/obfuscator/getting-started/authentication)と [Quota](/obfuscator/api/object/quota) を参照してください。
