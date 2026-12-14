---
title: "Security"
description: "How to protect your key and what the obfuscation protects."
order: 70
---

## Protect the key

- Never put the key in a script that runs on the client: in the game, in the browser, in an executor or in an app you distribute. Use the key only on your server, on your computer or in CI.
- Keep the key in an environment variable or a vault, never in source code or in a repository.
- Give each key only what it needs. Monitoring: `obf.read` only. Build: `obf.write` and `obf.read`.
- Use one key per place (one for CI, another for your PC). If one leaks, you revoke only that one.
- Use an expiry on temporary keys, such as those for a test or a contractor.
- If a key leaks, regenerate it at once on the keys screen. The old token stops at the same instant.
- Check the last use on the keys screen. Use you do not recognize is a sign of a leak.
- Call the API from your server, not straight from the browser.

## About the obfuscation

Do not keep secrets inside scripts that go to the client, even obfuscated. Obfuscation makes reading much harder, but no obfuscation is impossible to study.

## About your data

- Our servers never run your code.
- The original code is not stored: we keep only its SHA-256 digest and its size.
- The result is available for 24 hours and then deleted.

Reading the key without writing it in the code:

```js
const key = process.env.AW_KEY;
if (!key) throw new Error("Set the AW_KEY variable.");
```

See [Authentication](/obfuscator/getting-started/authentication) and the [FAQ](/obfuscator/faq).
