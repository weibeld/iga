# Ninja — Concept Doc

## Goal

A kanji dictionary that aggregates content from multiple reference works so that you can look up any kanji and see at a glance what each work says about it — its mnemonic, etymological analysis, component breakdown, keyword, etc.

---

## Intended Sources

- **Heisig** — *Remembering the Kanji*: keywords and mnemonics/stories
- **Henshall** — *A Guide to Remembering Japanese Characters*: etymological analyses and mnemonics
- **De Roo** — *2001 Kanji*: component analyses and De Roo codes
- **Outlier Kanji Dictionary**: linguistic/etymological analyses
- Possibly more

---

## Data Acquisition

In the most extreme case: scanning owned physical copies and extracting data via OCR or manual entry. Licensing is explicitly out of scope for now. The project could operate as a purely personal app with no public access, which sidesteps most licensing concerns.

---

## Relation to Shiro

Ninja is a potential downstream application of Shiro (the Japanese language data service). Shiro would provide the base kanji data layer (Unicode metadata, radical info, etc.); Ninja layers the aggregated reference-work content on top.
