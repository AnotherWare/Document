---
title: "Segurança"
description: "Como proteger a sua chave e o que a ofuscação protege."
order: 70
---

## Proteja a chave

- Nunca coloque a chave num script que roda no cliente: no jogo, no navegador, num executor ou num app que você distribui. Use a chave só no seu servidor, no seu computador ou no CI.
- Guarde a chave em variável de ambiente ou cofre, nunca no código-fonte nem em repositório.
- Dê a cada chave só o que ela precisa. Monitoramento: só `obf.read`. Build: `obf.write` e `obf.read`.
- Use uma chave por lugar (uma para o CI, outra para o seu PC). Se uma vazar, você revoga só ela.
- Use validade em chaves temporárias, como as de um teste ou de um prestador de serviço.
- Vazou? Regenere na hora na tela de chaves. O token antigo para no mesmo instante.
- Confira o último uso na tela de chaves. Uso que você não reconhece é sinal de vazamento.
- Chame a API do seu servidor, não direto do navegador.

## Sobre a ofuscação

Não guarde segredos dentro dos scripts que vão para o cliente, mesmo ofuscados. A ofuscação torna a leitura muito mais difícil, mas nenhuma ofuscação é impossível de estudar.

## Sobre os seus dados

- Nossos servidores nunca executam o seu código.
- O código original não é guardado: guardamos só o resumo SHA-256 e o tamanho.
- O resultado fica disponível por 24 horas e depois é apagado.

Ler a chave sem escrevê-la no código:

```js
const chave = process.env.AW_KEY;
if (!chave) throw new Error("Defina a variável AW_KEY.");
```

Veja [Autenticação](/obfuscator/getting-started/authentication) e as [Perguntas frequentes](/obfuscator/faq).
