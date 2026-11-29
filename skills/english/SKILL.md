---
name: english
description: 'English checklist for the copy editor, covering American and British English in one skill. Use with /copy-editor, or directly as /copy-editor:english, to proofread, copy edit or translation-review English text. Detects US or UK and never mixes them, checks spelling, vocabulary, punctuation, dates and common grammar errors, and catches false friends from Dutch and Macedonian writers.'
license: MIT
---

# English checklist

Follow the method in the copy-editor skill: modes, register, offensive words, proof and report. If it isn't loaded, read `../copy-editor/SKILL.md`. This file holds what is specific to English.

## Variant: US or UK, never both

Detect the variant from the text: spelling, vocabulary and date format. If the text gives no clue, or the user didn't say, ask once. Mixing the two is a **consistency** finding, even when each word on its own is correct.

| Area | US | UK |
|---|---|---|
| -or / -our | color, favorite | colour, favourite |
| -er / -re | center, theater | centre, theatre |
| -ize / -ise | organize | organise (Oxford spelling: organize; pick one) |
| doubled l | traveled, canceled | travelled, cancelled |
| -se / -ce (noun) | license, defense | licence, defence |
| other | gray, program, aluminum, mom | grey, programme, aluminium, mum |
| vocabulary | apartment, truck, cookie, fall, vacation, sidewalk, soccer | flat, lorry, biscuit, autumn, holiday, pavement, football |
| dates | 11/29/2026, November 29, 2026 | 29/11/2026, 29 November 2026 |
| quotes | "double", punctuation inside: "done." | 'single' common; logical punctuation: 'done'. |
| collective nouns | the team **is** | the team **is** or **are** |

Numeric dates are ambiguous between the variants: 03/04 is March or April. Suggest a spelled-out month in anything international.

## Grammar and usage

- Agreement: subject and verb, pronoun and antecedent. Singular *they* is correct.
- Confusables: *its/it's*, *their/there/they're*, *your/you're*, *affect/effect*, *then/than*, *lose/loose*, *fewer/less* (*less* with count nouns is common in speech; flag it only in formal text).
- Comma splices and run-ons in formal text; dangling modifiers ("Walking home, the rain started").
- Tense consistency within a passage.
- Articles: missing or extra *a/an/the*. This is the most common error from Dutch and Macedonian writers, because Macedonian has no indefinite article and puts the definite one on the end of the word.
- Prepositions: *depend on* (not *of*), *interested in*, *on the bus*, *at the weekend* (UK) or *on the weekend* (US).
- Hyphens: compound adjectives before a noun are hyphenated (*a well-known author*), but not after it (*the author is well known*).
- Serial (Oxford) comma: standard in US style guides, optional in UK. Whichever the text uses, keep it consistent.

## Register

Contractions, *gonna*, *kinda* and slang are fine in informal text and dialogue. *Who* for *whom* is normal outside very formal writing. Flag only what clashes with the text's register.

## False friends

| Writer's language | Looks like | Means | Not |
|---|---|---|---|
| Dutch | *eventueel* | possibly | eventually (*uiteindelijk*) |
| Dutch | *actueel* | current, topical | actual (*werkelijk*) |
| Dutch | *controleren* | to check | to control (*beheersen*) |
| Dutch | *sympathiek* | likeable | sympathetic (*meelevend*) |
| Dutch | *braaf* | well-behaved | brave (*dapper*) |
| Dutch | *bekomen* | to recover | to become (*worden*) |
| Macedonian | *евентуално* | possibly | eventually |
| Macedonian | *актуелен* | current, topical | actual |
| Macedonian | *симпатичен* | likeable | sympathetic |
| Macedonian | *гимназија* | secondary school | gym |
| Macedonian | *магацин* | warehouse | magazine |

Also watch for word-for-word calques: "I have 30 years" (for "I am 30"), "make a photo" (for "take a photo"), "since two years" (for "for two years").
