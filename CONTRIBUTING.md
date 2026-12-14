# Contributing

Thanks for helping with the AnotherWare docs. Every change goes through a pull request, and a maintainer reviews it before it is merged. After the merge the website picks up the change within a few minutes.

## Where pages live

```
<language>/<project>/<path>.md     a page without child pages
<language>/<project>/<path>/index.md   a page with child pages (a section)
<language>/<project>/index.md      the project's home page
```

- `<language>` is `en`, `pt-br` or `ja`. English (`en/`) is the source.
- `<project>` is the documentation project, for example `obfuscator`.
- The path becomes the address on the site: `en/obfuscator/getting-started/quickstart.mdx` is shown at `/en/obfuscator/getting-started/quickstart/`.
- Use lowercase letters, digits and hyphens in file and folder names.
- `README.md` files are for people browsing GitHub; the site does not show them as pages.

## Front matter

Every page starts with a front matter block:

```yaml
---
title: "Quickstart"
description: "Obfuscate your first script in five minutes."
order: 10
---
```

| Field | Required | What it does |
| --- | --- | --- |
| `title` | yes | Page title, shown in the heading, the sidebar and the browser tab. |
| `description` | yes | One sentence, shown in search results and link previews. |
| `order` | yes | Position among sibling pages, smallest first. Leave gaps (10, 20, 30) so a page can go in between later. |

Keep `order` the same in every language: the sidebar order comes from the English page.

## Add a page

1. Create the file in `en/<project>/` at the path you want, with the front matter above.
2. If the new page goes under a page that has no children yet, turn that page into a section: move `foo.md` to `foo/index.md`, in every language folder, so the paths stay the same.
3. Open a pull request. Translations are welcome but not required: until a page is translated, the site shows the English version with a notice.

## Add or fix a translation

1. Copy the English file to the same path in the language folder (`pt-br/` or `ja/`), or open the existing translation.
2. Translate `title`, `description` and the text. Keep `order` as it is.
3. Write naturally for native readers; do not translate word for word.
4. Do not translate code blocks, inline code, identifiers, API names, macro names, URLs or link targets.
5. When the English page changes, update the translations in the same pull request if you can, or open an issue so someone else can.

## Writing

- Plain Markdown works everywhere. Pages that use components end in `.mdx`.
- Components used in these docs:
  - `<Callout type="info" title="...">` (types: `info`, `warn`, `error`)
  - `<Tabs>` with `<Tab value="Tab name">`
  - `<Steps>` with `<Step>` (start each step with a `###` heading)
  - `<Cards>` with `<Card title="..." href="..." description="..." />`
  - `<Accordions>` with `<Accordion title="...">`
- Expressions in `{...}`, `import`/`export` lines and scripts are not run. Use the components above and plain Markdown.
- Link to another page with its site path, without the language: `[Billing](/obfuscator/getting-started/billing)`. The site keeps the reader's language.
- Use fenced code blocks with a language tag (`lua`, `bash`, `json`, `js`, `python`, `powershell`).
- Never put real API keys, tokens or personal data in examples.

## Credits

Each page shows the GitHub accounts that committed to its file, with avatar and profile link. E-mail addresses are never shown. To be credited, commit with an e-mail that is linked to your GitHub account (or use GitHub's `noreply` address).

## Review

Pull requests need an approval from a code owner (see `.github/CODEOWNERS`). Small fixes are usually merged quickly; new pages may get questions first.
