---
name: macedonian
description: 'Macedonian checklist for the copy editor (лектор), for standard Macedonian in Cyrillic. Use with /copy-editor, or directly as /copy-editor:macedonian, to proofread, copy edit (лекторирање) or translation-review Macedonian text. Checks spelling per the official spelling rules (Правопис), the three definite article series, clitic order, ќ/ѓ, mixed Latin and Cyrillic letters and quotation marks; accepts everyday speech; flags Serbian and Bulgarian borrowings and false friends with English.'
license: MIT
---

# Macedonian checklist (лекторирање)

Follow the method in the copy-editor skill: modes, register, offensive words, proof and report. If it isn't loaded, read `../copy-editor/SKILL.md`. This file holds what is specific to Macedonian.

The standard here is the Macedonian literary language, as set out in **Правопис на македонскиот литературен јазик**, written in Cyrillic.

## Spelling and grammar

- **Definite article: three series**, agreeing in gender and number.
  - Neutral: *-от/-та/-то/-те*
  - Near: *-ов/-ва/-во/-ве*
  - Far: *-он/-на/-но/-не*

  Check agreement, and that the series is used consistently where the text means the neutral one.
- **Clitic order.** Dative before accusative, before a finite verb: *Му го дадов*, *Ќе му го дадам*. After an imperative: *Дај ми го!* Flag clitics in the wrong position, and a missing clitic doubling where the standard requires it (*Го видов Марко*).
- **Future and negation.** *ќе* is a separate word: *ќе дојдам*. The negative future is *нема да дојдам*; *не ќе дојдам* is archaic or poetic.
- **Letters.** *ќ, ѓ, ѕ, џ, љ, њ, ј* must be the Macedonian Cyrillic letters. Flag Serbian *ћ/ђ*.
- **Mixed scripts.** Flag Latin letters inside Cyrillic words (Latin *a, e, o, j, c, x* look identical). They break search, sorting and spell checkers.
- **Capitals.** Days and months are lowercase (*понеделник*, *јануари*), and so are nationality adjectives (*македонски*, *англиски*).
- **Quotation marks:** „…“ (low, then high). Flag "…" in edited text.
- **Commas.** Before subordinate clauses with *дека*, *што*, *кој/која/кое*, *кога*, *ако*. Not before a simple *и* joining two words.
- **Loanwords** follow the Правопис transcription rules. Keep one spelling per name throughout (style sheet).

## Register: everyday Macedonian is correct

Spoken forms, colloquial words and common borrowings people really use are fine in informal text and dialogue. Flag only what clashes with the text's register, or is wrong in standard writing.

Latin script (latinica) in chats and social media is normal informally. Note it, offer a Cyrillic version when the text is meant for publishing, and keep the user's choice.

## Serbian and Bulgarian borrowings: flag, suggest the standard word

| Borrowed | Standard Macedonian |
|---|---|
| да ли | дали |
| тачно | точно |
| сутра | утре |
| вечерас | вечерва |
| кашика | лажица |
| уствари | всушност |

Mark the confidence of each one. Some borrowings are common in speech: they're fine in dialogue, but flag them in standard text.

## False friends with English

| Macedonian | Means | Not |
|---|---|---|
| евентуално | possibly | eventually (*на крајот*) |
| актуелен | current, topical | actual (*вистински*) |
| симпатичен | likeable | sympathetic (*сочувствителен*) |
| гимназија | secondary school | gym (*теретана*) |
| магацин | warehouse | magazine (*списание*) |

## When unsure

Macedonian standard usage moves, and online sources disagree. For any rule you're not certain of, give the finding medium or low confidence, and point to the Правопис or a native editor rather than stating it as fact.
