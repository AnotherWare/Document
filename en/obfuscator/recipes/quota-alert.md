---
title: "Quota alert"
description: "Get a warning when the monthly quota is running out, using a read-only key."
order: 50
---

```shell
left=$(curl -s "https://api.anotherware.net/obf/v1/usage" -H "Authorization: Bearer $AW_KEY" \
  | jq '.data.quota.remaining')
if [ "$left" != "null" ] && [ "$left" -lt 5 ]; then
  echo "Warning: only $left obfuscations left this month."
fi
```

- `quota.remaining` is how much quota is left. `null` means unlimited.
- The script warns when fewer than 5 are left.

A key with only `obf.read` is enough for this. If it leaks, nobody can spend your quota. See [Authentication](/obfuscator/getting-started/authentication) and [Quota](/obfuscator/api/object/quota).
