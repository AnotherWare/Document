**English** · [Português (Brasil)](README.pt-BR.md) · [日本語](README.ja.md)

# AnotherWare Docs

Official documentation for AnotherWare. The website reads its pages directly from this repository, so a merged pull request shows up on the site within minutes, and the people who wrote a page are credited on it.

## Layout

```
en/                  English (the source of every page)
  README.md
  obfuscator/        one folder per documentation project
    index.mdx        the project's home page
    getting-started/
      index.mdx      a page that has child pages
      quickstart.mdx a page without children
pt-br/               Brazilian Portuguese, same paths as en/
ja/                  Japanese, same paths as en/
```

- English is the source. Every page exists in `en/` first.
- A translation lives at the same relative path in its language folder: `en/obfuscator/faq.md` becomes `pt-br/obfuscator/faq.md` and `ja/obfuscator/faq.md`.
- If a page is missing in a language, the site shows the English page with a notice.

## Contributing

Anyone can fix a typo, improve an example, add a page or translate one. Read [CONTRIBUTING.md](CONTRIBUTING.md), then open a pull request.

## Languages

| Folder | Language |
| --- | --- |
| [`en/`](en/README.md) | English |
| [`pt-br/`](pt-br/README.md) | Português (Brasil) |
| [`ja/`](ja/README.md) | 日本語 |
