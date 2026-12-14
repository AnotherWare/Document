---
title: "Quota"
description: "POST /jobs と GET /usage が返す月間クォータです。"
order: 20
---

# Object: Quota

ジョブの作成時は `data.quota` に、また[使用状況の取得](/obfuscator/api/category/usage)でも返されます。サブスクリプションもボーナスもないアカウントでは `max_preset: null` となり、すべてプリペイドクレジットで支払われます。

## Fields

---

```txt
integer | null allowance
```
当月の難読化の総回数です。`null` は無制限を表します。

```txt
integer used
```
当月にすでに使用した回数です。

```txt
integer | null remaining
```
残りの回数です。`null` は無制限を表します。

```txt
string | null max_preset
```
クォータが対象とする最も強いプリセットです。`null` は、どのプリセットも対象外であることを表します。詳しくは[Preset](/obfuscator/api/enum/preset)を参照してください。

```txt
date resets_at
```
クォータがリセットされる日時です。毎月1日の午前0時（UTC）です。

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

残りは1回です。`maximum`（2回分を消費）は、クレジットがあればプリペイドクレジットで支払われます。
