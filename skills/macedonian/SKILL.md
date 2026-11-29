---
name: macedonian
description: 'Macedonian checklist for the copy editor (лектор), for standard Macedonian in Cyrillic. Use with /copy-editor, or directly as /copy-editor:macedonian, to proofread, copy edit (лекторирање) or translation-review Macedonian text. Checks spelling per the official spelling rules (Правопис), the three definite article series, clitic order, ќ/ѓ, mixed Latin and Cyrillic letters and quotation marks; accepts everyday speech; flags non-Macedonian words and false friends with English.'
license: MIT
---

# Macedonian checklist (лекторирање)

Follow the method in the copy-editor skill: modes, register, offensive words, proof and report. If it isn't loaded, read `../copy-editor/SKILL.md`. This file holds what is specific to Macedonian.

The standard here is the Macedonian literary language, as set out in **Правопис на македонскиот литературен јазик**, written in Cyrillic.

## Spelling and grammar

- **Definite article: three series**, agreeing in gender and number.
  - Neutral: _-от/-та/-то/-те_
  - Near: _-ов/-ва/-во/-ве_
  - Far: _-он/-на/-но/-не_

  Check agreement, and that the series is used consistently where the text means the neutral one.

- **Clitic order.** Dative before accusative, before a finite verb: _Му го дадов_, _Ќе му го дадам_. After an imperative: _Дај ми го!_ Flag clitics in the wrong position, and a missing clitic doubling where the standard requires it (_Го видов Марко_).
- **Future and negation.** _ќе_ is a separate word: _ќе дојдам_. The negative future is _нема да дојдам_; _не ќе дојдам_ is archaic or poetic.
- **Letters.** _ќ, ѓ, ѕ, џ, љ, њ, ј_ must be the Macedonian Cyrillic letters. Flag non-Macedonian letters such as _ћ/ђ_.
- **Mixed scripts.** Flag Latin letters inside Cyrillic words (Latin _a, e, o, j, c, x_ look identical). They break search, sorting and spell checkers.
- **Capitals.** Days and months are lowercase (_понеделник_, _јануари_), and so are nationality adjectives (_македонски_, _англиски_).
- **Quotation marks:** „…“ (low, then high). Flag "…" in edited text.
- **Commas.** Before subordinate clauses with _дека_, _што_, _кој/која/кое_, _кога_, _ако_. Not before a simple _и_ joining two words.
- **Loanwords** follow the Правопис transcription rules. Keep one spelling per name throughout (style sheet).

## Register: everyday Macedonian is correct

Spoken forms, colloquial words and common borrowings people really use are fine in informal text and dialogue. Flag only what clashes with the text's register, or is wrong in standard writing.

Latin script (latinica) in chats and social media is normal informally. Note it, offer a Cyrillic version when the text is meant for publishing, and keep the user's choice.

## Non-Macedonian words: flag, suggest the standard word

| Non-Macedonian | Standard Macedonian |
| -------------- | ------------------- |
| да ли          | дали                |
| тачно          | точно               |
| сутра          | утре                |
| вечерас        | вечерва             |
| кашика         | лажица              |
| уствари        | всушност            |

Mark the confidence of each one. Some borrowings are common in speech: they're fine in dialogue, but flag them in standard text.

## False friends with English

| Macedonian | Means            | Not                            |
| ---------- | ---------------- | ------------------------------ |
| евентуално | possibly         | eventually (_на крајот_)       |
| актуелен   | current, topical | actual (_вистински_)           |
| симпатичен | likeable         | sympathetic (_сочувствителен_) |
| гимназија  | secondary school | gym (_теретана_)               |
| магацин    | warehouse        | magazine (_списание_)          |

## When unsure

Macedonian standard usage moves, and online sources disagree. For any rule you're not certain of, give the finding medium or low confidence, and point to the Правопис or a native editor rather than stating it as fact.
