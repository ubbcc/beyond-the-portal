---
name: bilingual-chapter-pipeline
description: >-
  End-to-end review, finalization, English translation, book.json registration,
  and bilingual HTML/XeLaTeX PDF build verification for Beyond the Portal
  (《门扉之外》) chapters. Use when the user asks to review a Chinese draft,
  finalize a chapter, translate a chapter to English, or publish/build a chapter.
---

# Bilingual Chapter Review & Publishing Pipeline

Follow this runbook when auditing a Chinese draft or publishing a finalized bilingual chapter for *Beyond the Portal* (`《门扉之外》`).

## Phase 1: Chinese Draft Review & Revision

1. **Load continuity context** before judging prose:
   - Read `01_世界观设定.md`, `02_人物与阵营.md`, `03_全书大纲.md`, `GLOSSARY.md`, and relevant passages from prior chapters in `manuscript/zh/`.
2. **Audit logic & continuity first** (higher priority than surface polish):
   - **Cross-chapter elapsed time**: Sum explicit durations from prior chapters so relative time markers never contradict earlier arcs.
   - **Intra-chapter clock**: Verify same-day causality (incident → discovery/report → broadcast → character reaction → travel time).
   - **Units & technical bounds**: Check exact numerical units against earlier chapters and verify air-gapped/offline mechanics never imply covert network telemetry.
   - **Character knowledge & realism**: Ensure characters do not forget facts they established earlier, and verify covert or street-level interactions use mundane, low-suspicion behavior rather than overly specific instructions.
   - **World invariants**: No real-world country slips (`全美`/`美国`); Wall Street market colors (`绿涨红跌`); A\ internal documents stay in chilly corporate/compliance euphemism.
3. **Audit prose & collocations** (pair with the `human-writing` skill when available):
   - Flag multi-noun bureaucratic coinages, stacked technical modifiers inside spoken dialogue, English-order numeral calques (`批次零一`), repetitive props or verbatim character-card echoes, and post-action emotional summaries.
   - If `human-writing`'s `scripts/check_prose.py` is installed, run it on `manuscript/zh/<chapter>.md` and verify zero hard-ban violations.
4. **Confirm plot/scope decisions** with the user when a logic fix offers multiple story directions; once approved, apply edits, perform a full top-to-bottom cold read, verify with `python scripts/build.py --html-only`, and **create a local Git commit** for this revision pass (`fix(manuscript): ...`) so the user can diff it cleanly before moving to translation.

## Phase 2: English Translation & `book.json` Registration

1. **Harvest canonical English names before writing**:
   - Search `manuscript/en/` and `GLOSSARY.md` for recurring characters, factions, locations, bond tranches, code identifiers, and recurring props so spellings match prior chapters verbatim.
2. **Draft `manuscript/en/<slug>.md`**:
   - Start with a single H1 (`# Chapter N: Title`), matching the Chinese chapter's scene breaks (`---`) and supported Markdown blocks (`scripts/build.py` parser).
   - Use `A\\` in English Markdown so both GitHub and `scripts/build.py` render `A\`.
   - Maintain dry literary dystopian tone—natural spoken dialogue, no stiff translationese.
3. **Register in `manuscript/book.json`**:
   - Add the chapter entry under both `"en"` and `"zh"` with the **exact same `slug`**.

## Phase 3: Build Verification & Local Commit

1. **Build site and PDFs**:
   - Run `python scripts/build.py` (or `python scripts/build.py --html-only` if XeLaTeX is unavailable).
2. **Verify rendered output**:
   - Confirm `dist/<vol>/<slug>.html` and `dist/zh/<vol>/<slug>.html` exist, cross-language `lang-switch` links resolve to each other, `A\` renders as a single backslash, and `dist/pdf/beyond-the-portal-en.pdf` + `dist/pdf/beyond-the-portal-zh.pdf` are updated.
3. **Check spoiler hygiene & commit locally**:
   - Run `git status --short` and verify no `.gitignore`d files (`02_人物与阵营.md`, `03_全书大纲.md`, `notes/`, `dist/`) are staged.
   - Always create a clean local Git commit after each completed revision or bilingual publish pass (`feat(manuscript): ...` / `fix(manuscript): ...`) so every edit round stays traceable; push only if explicitly requested.
