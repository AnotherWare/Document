---
title: "Scope"
description: "As duas permissões de uma chave de API."
order: 40
---

# Enum: Scope

Um escopo é uma permissão da chave. Veja [Autenticação](/obfuscator/getting-started/authentication).

## Valores

---

| Valor | Libera |
|---|---|
| `obf.write` | `POST /obf/v1/jobs` (ofuscar; gasta cota ou crédito). |
| `obf.read` | `GET /obf/v1/jobs/ID`, `GET /obf/v1/jobs/ID/result` e `GET /obf/v1/usage`. |

Uma chave sem o escopo da rota recebe `403`:

```json
{ "error": "missing scope obf.write", "code": "42501" }
```

- Um servidor que ofusca na hora do build precisa de `obf.write` e `obf.read`.
- Um painel que só mostra quanto falta da cota precisa só de `obf.read`: mesmo que essa chave vaze, ninguém consegue gastar a sua cota com ela.
