---
title: "Virtualization"
description: "Macros that choose, function by function, what runs inside the virtual machine."
order: 40
---

In all four presets your code runs inside a virtual machine (VM), which is safer but slower than plain Luau. These macros choose, per function, what must stay in the VM, what leaves it, and what stops capturing outer variables.

| Macro | Signature | Purpose |
|---|---|---|
| [AW_VIRTUALIZE](/obfuscator/macros/virtualization/aw-virtualize) | `function AW_VIRTUALIZE(f: function literal)` | The function must run in the VM, or the build fails. |
| [AW_NO_VIRTUALIZE](/obfuscator/macros/virtualization/aw-no-virtualize) | `function AW_NO_VIRTUALIZE(f: function literal)` | The function stays plain Luau, outside the VM, for hot code. |
| [AW_NO_UPVALUES](/obfuscator/macros/virtualization/aw-no-upvalues) | `function AW_NO_UPVALUES(f: function literal)` | Outer constants are written into the function, so it captures no local. |
