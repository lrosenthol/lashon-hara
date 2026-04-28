# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

This is **not a software project**. It is a scholarly paper — *"Lashon HaRa in a Time of Fake News"* by Leonard Rosenthol — authored as a collection of interlinked Markdown files. There is no build system, no test suite, no package manager, and no code to execute. Work in this repo is **prose editing, citation management, and structural revision**.

The original source is `../Lashon Hara in a time of Fake News.docx` (sibling to this repo, not tracked in git). The Markdown files were derived from it and are now the canonical version.

## Repository Layout

The repo is flat — every chapter is a top-level `.md` file. There are no subdirectories for content. The intended reading order is encoded in `README.md`'s table of contents and in the `Navigation` / breadcrumb sections of each chapter:

```
introduction → lashon-hara-in-the-text → closer-look → the-written-word →
at-internet-speed → without-a-relationship → fake-news → unsafe-consumption →
think-before-you-act → repairing-what-is-broken → conclusion → bibliography
```

`README.md` and `bibliography.md` are the two cross-cutting indexes — changes to chapter titles, filenames, or source citations need to be reflected in both.

## Conventions to Preserve When Editing

These patterns are consistent across every chapter and should be maintained when adding or modifying content:

- **Breadcrumb navigation.** Every chapter (except `introduction.md` and `bibliography.md`) opens with `← [Previous] | [Next] →` and closes with the same line plus a `*Licensed under [CC BY 4.0](../LICENSE).*` footer. Note the `../LICENSE` path — chapters live alongside `LICENSE` but the link is written as if from a subdirectory; this is intentional and present throughout.
- **Sefaria links for primary sources.** Biblical and Talmudic citations link to `https://www.sefaria.org/...?lang=bi` (bilingual view). New primary-source citations should follow this pattern and also be added to `bibliography.md`.
- **Hebrew + transliteration + translation.** First mention of a Hebrew term uses the form `*lashon hara* (לשון הרע)` or `***motzi shem ra*** (מוציא שם רע — "literal gloss")`. All Hebrew shall contain nikkudot (vocalization). Subsequent mentions use just italicized transliteration. The "Key Concepts" / "Summary of Key Terms" tables in `README.md` and `closer-look.md` are the authoritative glossary — keep them in sync.
- **Summary tables at chapter ends.** Most chapters end with a `## Key Sources` or `## Summary` table. When adding material mid-chapter, update the corresponding table.
- **Cross-references.** Chapters cite each other inline (e.g., "see [at-internet-speed.md](./at-internet-speed.md)"). Renaming a file requires grepping for and updating every inbound link.

## Working with This Repo

- **No build / lint / test commands exist.** Don't fabricate them. Markdown previews via the editor or `git diff` are the only validation.
- **Sources are load-bearing.** This is a halachic paper — claims about what a particular *posek* or text says must be backed by a citation already present in `bibliography.md`, or the bibliography must be updated alongside the claim. Do not paraphrase rabbinic positions without a source.
- **License is CC BY 4.0.** Attribution to Leonard Rosenthol must be preserved on derivative content.
