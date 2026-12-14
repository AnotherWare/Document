[English](README.md) · **Português (Brasil)** · [日本語](README.ja.md)

# Documentação do AnotherWare

Esta é a documentação oficial do AnotherWare. O site lê as páginas direto deste repositório: depois que um pull request é aceito, a mudança aparece no site em poucos minutos, e quem escreveu a página ganha o crédito nela.

## Como está organizado

```
en/                  inglês (a origem de todas as páginas)
  README.md
  obfuscator/        uma pasta para cada projeto de documentação
    index.mdx        a página inicial do projeto
    getting-started/
      index.mdx      uma página que tem páginas filhas
      quickstart.mdx uma página sem filhas
pt-br/               português do Brasil, com os mesmos caminhos de en/
ja/                  japonês, com os mesmos caminhos de en/
```

- O inglês é a origem. Toda página nasce primeiro em `en/`.
- A tradução fica no mesmo caminho dentro da pasta do idioma: `en/obfuscator/faq.md` vira `pt-br/obfuscator/faq.md` e `ja/obfuscator/faq.md`.
- Se uma página ainda não existe em um idioma, o site mostra a versão em inglês com um aviso.

## Como contribuir

Qualquer pessoa pode corrigir um erro, melhorar um exemplo, criar uma página ou traduzir uma. Leia o [CONTRIBUTING.md](CONTRIBUTING.md) (em inglês) e abra um pull request.

## Idiomas

| Pasta | Idioma |
| --- | --- |
| [`en/`](en/README.md) | English |
| [`pt-br/`](pt-br/README.md) | Português (Brasil) |
| [`ja/`](ja/README.md) | 日本語 |
