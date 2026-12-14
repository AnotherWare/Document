---
title: "Preset"
description: "4段階の保護レベルと、それぞれのクォータ消費量およびクレジット価格です。"
order: 10
---

# Enum: Preset

[ジョブの作成](/obfuscator/api/category/jobs)の `preset` オプションです。`source`、プリセット、`seed` が同じであれば、どのプリセットでも同じ出力が得られます。

## Values

---

| Value | クォータ消費回数 | クレジット価格 | 用途 |
|---|---|---|---|
| `minimum` | 1 | US$ 0.05（`5` セント） | テストやシンプルなスクリプト。 |
| `balanced` | 1 | US$ 0.10（`10` セント） | 平文のまま残したくない文字列がある場合。 |
| `strong` | 1 | US$ 0.20（`20` セント） | 販売するスクリプトにおすすめです。 |
| `maximum` | 2 | US$ 0.50（`50` セント） | 最も価値の高いコード向けです。 |

- クォータは `quota.max_preset` までのプリセットを対象とします。プリペイドクレジットはどのプリセットにも使えます。
- サイズ料金はクレジットでの支払い時のみ、50 KBごとに加算されます。詳しくは[Usage](/obfuscator/api/object/object-usage)を参照してください。
- 未知の値を指定すると `400` が返ります。詳しくは[ErrorCode](/obfuscator/api/enum/error-code)を参照してください。

```json
{ "source": "print('oi')", "preset": "strong" }
```
