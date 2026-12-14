[English](README.md) · [Português (Brasil)](README.pt-BR.md) · **日本語**

# AnotherWare ドキュメント

AnotherWare の公式ドキュメントです。Web サイトはこのリポジトリから直接ページを読み込みます。プルリクエストがマージされると数分でサイトに反映され、ページを書いた人の名前がそのページにクレジットとして表示されます。

## 構成

```
en/                  英語（すべてのページの原文）
  README.md
  obfuscator/        ドキュメントのプロジェクトごとに 1 フォルダー
    index.mdx        プロジェクトのトップページ
    getting-started/
      index.mdx      子ページを持つページ
      quickstart.mdx 子ページを持たないページ
pt-br/               ブラジルポルトガル語（パスは en/ と同じ）
ja/                  日本語（パスは en/ と同じ）
```

- 原文は英語です。どのページもまず `en/` に作成します。
- 翻訳は各言語フォルダー内の同じ相対パスに置きます。たとえば `en/obfuscator/faq.md` の翻訳は `pt-br/obfuscator/faq.md` と `ja/obfuscator/faq.md` です。
- ある言語にまだページがない場合、サイトはお知らせを添えて英語版を表示します。

## コントリビュート

誤字の修正、サンプルの改善、新しいページの追加や翻訳など、どなたでも歓迎します。[CONTRIBUTING.md](CONTRIBUTING.md)（英語）を読んでから、プルリクエストを作成してください。

## 言語

| フォルダー | 言語 |
| --- | --- |
| [`en/`](en/README.md) | English |
| [`pt-br/`](pt-br/README.md) | Português (Brasil) |
| [`ja/`](ja/README.md) | 日本語 |
