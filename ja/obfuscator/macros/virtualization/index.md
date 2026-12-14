---
title: "仮想化"
description: "関数ごとに、仮想マシン内で実行する対象を選ぶマクロです。"
order: 40
---

4 つのプリセットすべてで、コードは仮想マシン (VM) 内で実行されます。通常の Luau より安全ですが、実行速度は遅くなります。ここで紹介するマクロを使うと、関数ごとに、VM 内に必ず残すもの、VM の外に出すもの、外側の変数をキャプチャしないようにするものを指定できます。

| マクロ | シグネチャ | 用途 |
|---|---|---|
| [AW_VIRTUALIZE](/obfuscator/macros/virtualization/aw-virtualize) | `function AW_VIRTUALIZE(f: function literal)` | 関数を必ず VM 内で実行します。実現できない場合はビルドが失敗します。 |
| [AW_NO_VIRTUALIZE](/obfuscator/macros/virtualization/aw-no-virtualize) | `function AW_NO_VIRTUALIZE(f: function literal)` | 関数を VM の外の通常の Luau として残します。実行回数の多いコード向けです。 |
| [AW_NO_UPVALUES](/obfuscator/macros/virtualization/aw-no-upvalues) | `function AW_NO_UPVALUES(f: function literal)` | 外側の定数を関数内に書き込み、ローカル変数をキャプチャしない関数にします。 |
