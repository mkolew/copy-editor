<p align="center">
  <img src="assets/hero.svg" alt="A handwritten page corrected in red: a word struck, a word inserted, a tick in the margin" width="400">
</p>

<h1 align="center">copy-editor</h1>

<p align="center"><i>Every word checked. Your voice kept.</i></p>

<p align="center">
  A Claude Code plugin that works as a copy editor, also called a language editor,
  with one checklist skill per language.
</p>

## Install

```bash
/plugin install copy-editor --marketplace mkolew/copy-editor
```

Or from the [mkolew marketplace](https://github.com/mkolew/ai): `/plugin install copy-editor --marketplace mkolew/ai`.

Then `/copy-editor`, or just ask it to check a text.

## What it does

- **Copy edits** grammar, spelling, punctuation, word choice and consistency, keeping your voice.
  "Just proofread" switches to typos and punctuation only.
- **Reviews translations** for meaning, nuance, register and false friends. Dutch _vocht_ is
  "damp" on a wall, not just the dictionary's "moisture".
- **Checks word lists and app strings** (CSV, JSON, .po): wrong translations, words nobody uses,
  duplicate prompts, and placeholders like `{name}` that must survive untouched.
- **Edits books** chapter by chapter, keeping a style sheet so names, spellings and numbers stay
  consistent.
- **Accepts everyday language.** Slang and informal grammar that people really use are correct.
  It flags only dated, regional or misused words.
- **Always flags offensive words** (slurs, insults, violent, sexual, sensitive) and asks you to
  keep, remove or replace each one. It never changes them silently.
- **Reports before editing**, with location, before and after, reason, severity and confidence,
  and touches files only after you approve.

## Languages included so far

| Skill                     | Covers                                                                        |
| ------------------------- | ----------------------------------------------------------------------------- |
| `/copy-editor:english`    | American and British English in one skill; detects which and never mixes them |
| `/copy-editor:dutch`      | Standard Dutch; flags regional words                                          |
| `/copy-editor:macedonian` | Standard Macedonian in Cyrillic, per the official spelling rules (Правопис)   |

`/copy-editor` detects the language and loads its checklist as `copy-editor:<language>`. Prompts to copy are in
[examples/prompts.md](examples/prompts.md).

## Development

```bash
pnpm verify   # manifests, every SKILL.md, links between them, README links
```

A new language is one folder, `skills/<language>/SKILL.md`, plus a line in the router that loads
`copy-editor:<language>`.

## License

[MIT](LICENSE)
