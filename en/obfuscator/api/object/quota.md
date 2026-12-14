---
title: "Quota"
description: "The monthly quota, returned in POST /jobs and GET /usage."
order: 20
---

# Object: Quota

Appears in `data.quota` when you create a job and in [Get usage](/obfuscator/api/category/usage). An account with no subscription and no bonus gets `max_preset: null`: everything is paid from the prepaid credit.

## Fields

---

```txt
integer | null allowance
```
Total obfuscations of the month. `null` means unlimited.

```txt
integer used
```
How many you already used this month.

```txt
integer | null remaining
```
How many are left. `null` means unlimited.

```txt
string | null max_preset
```
The strongest preset the quota covers. `null` means the quota covers none. See [Preset](/obfuscator/api/enum/preset).

```txt
date resets_at
```
When the quota resets: the first day of the month, at midnight UTC.

## Example

```json
{
  "allowance": 25,
  "used": 24,
  "remaining": 1,
  "max_preset": "strong",
  "resets_at": "2027-01-01T00:00:00"
}
```

One obfuscation is left. A `maximum` (which spends 2) would be paid from the prepaid credit, if there is any.
