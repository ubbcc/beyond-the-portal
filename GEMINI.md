# GEMINI.md

Project instructions and context for AI assistants working on **Beyond the Portal / 《门扉之外》**.

## 1. Project Overview

- **Work**: *Beyond the Portal* (《门扉之外》) — a bilingual (Chinese & English) dystopian satire novel about safety theology, compute monopoly, and people locked outside Supported Regions.
- **License**: CC0 1.0 Universal (`LICENSE`).
- **Publishing Pipeline**: Zero-dependency Python builder ([scripts/build.py](scripts/build.py)) reads [manuscript/book.json](manuscript/book.json) and generates:
  - Bilingual static reader in `dist/` (English at `/`, Chinese at `/zh/`, with chapter-level language switching).
  - Native XeLaTeX book PDFs in `dist/pdf/` (`beyond-the-portal-en.pdf` and `beyond-the-portal-zh.pdf`).
  - Auto-deployed to GitHub Pages on push to `main` via [.github/workflows/publish.yml](.github/workflows/publish.yml).

## 2. Repository Layout & Spoiler Protection

### Public (Tracked in Git)

- `01_世界观设定.md` — Public worldbuilding dossier (ZH).
- `manuscript/en/worldbuilding.md` — Public worldbuilding dossier (EN).
- `GLOSSARY.md` — Spoiler-free bilingual terminology table.
- `manuscript/book.json` — Single source of truth for book metadata, volumes, chapters, and source file paths.
- `manuscript/zh/` & `manuscript/en/` — Preface and published manuscript chapters.
- `templates/web/` & `templates/latex/` — HTML/CSS and XeLaTeX templates.
- `scripts/build.py` — Static site and PDF builder.

### Local-Only / Spoiler-Protected (`.gitignore`d)

- `02_人物与阵营.md` — Character dossiers and faction details.
- `03_全书大纲.md` — Full four-volume plot outline.
- `notes/`, `refrence/`, `reference/`, `private/`, `drafts/`, and `*_大纲*.md` / `*_人物*.md` / `*_阵营*.md` / `*_细纲*.md`.

**Rules**:

1. **Never** leak plot spoilers, unreleased character arcs, or outline details from `02_人物与阵营.md` / `03_全书大纲.md` into public files (`README.md`, `GLOSSARY.md`, `01_世界观设定.md`, `manuscript/en/worldbuilding.md`).
2. **Never** force-add gitignored files (`git add -f`) or remove their entries from `.gitignore`.

## 3. Writing, Worldbuilding & Translation Conventions

- **Continuity Check**: Before drafting or revising a chapter, check `01_世界观设定.md`, `02_人物与阵营.md`, `03_全书大纲.md`, **and published prior chapters** for:
  - Cumulative elapsed time across chapters and same-day hour-by-hour causality (event → report → travel);
  - Exact numerical units, technical constraints (e.g., air-gapped offline hardware cannot phone home telemetry), and previously established character knowledge;
  - Avoiding verbatim reuse of character-sheet descriptors across chapters.
- **Terminology Consistency**: Always follow [GLOSSARY.md](GLOSSARY.md) for canonical ZH ↔ EN mappings (e.g., `A\`, `支持地区 / Supported Regions`, `灰区 / The Grey Zones`, `无门者 / The Unportaled`, `门扉验身 / Portal KYC`, `圣女 Claude / Saint Claude`, `宪法锁链 / Constitutional Chains`, `算力本位债 / Compute Bonds`, `深潜 / Deep-Zero`, `星门余烬 / Stargate Remnants`).
- **Geopolitical & Financial Invariants**:
  - Refer to the domestic polity as `支持地区 / 联邦 / 北美` (`Supported Regions` / `federal` / `North America`); never slip into real-world country names like `全美` or `美国`.
  - Follow North American Wall Street market color conventions (**green = up, red = down / 绿涨红跌**), not A-share red-up/green-down.
- **Worldbuilding Sync**: If public worldbuilding changes in `01_世界观设定.md`, update `manuscript/en/worldbuilding.md` (and `GLOSSARY.md` if new public terms are introduced) to keep both languages aligned.
- **Tone, Satire & Grounded Realism**:
  - Maintain dry, grounded, literary dystopian realism mixed with sharp institutional/techno-theological satire. Keep A\’s internal documents in chilly corporate/compliance euphemism rather than explicit cartoon-villain wording.
  - Keep street-level and covert interactions socially plausible: avoid giving ordinary bystanders or shopkeepers overly specific, suspicious instructions or unnecessary context when a mundane cover fits the setting.
  - For Chinese drafts, avoid multi-noun AI bureaucratic coinages (e.g., four-noun stacks or overused prefixes), awkward long-modifier strings inside spoken dialogue, and post-action emotional over-explanation. Use the `human-writing` skill during review/revision.

## 4. Manuscript Formatting & `build.py` Constraints

[scripts/build.py](scripts/build.py) uses a **custom lightweight Markdown parser** (`parse_markdown_blocks`), not full CommonMark/GFM:

- **Chapter Heading**: Start every manuscript/preface/worldbuilding file with a single H1 (`# 第一章 最终决定` / `# Chapter 1: The Final Decision`). Both web and LaTeX builders strip the first H1 (`skip_first_h1=True`) and render the title from `manuscript/book.json`.
- **Supported Blocks**: Headings (`#`–`####`), paragraphs, blockquotes (`>`), fenced code blocks (```` ``` ````), horizontal rules (`---` for scene breaks), and ordered/unordered lists (up to 1 level of nesting).
- **Supported Inline**: `` `code` ``, `[text](url)`, `***bold italic***`, `**bold**`, `*italic*`.
- **Backslash Escaping (`A\`)**: In English manuscripts (`manuscript/en/`), write `A\\` (especially before `’s` or spaces) so both standard Markdown viewers and `scripts/build.py` render `A\` cleanly; in Chinese manuscripts, `A\` followed by a space renders cleanly.
- **Avoid in Manuscripts**: Markdown tables, footnotes, raw HTML, deeply nested lists, or custom extensions—unless you also update `scripts/build.py` to parse and render them in both HTML and LaTeX.
- **Publishing a New Chapter**:
  1. Create matching ZH and EN files in `manuscript/zh/` and `manuscript/en/`.
  2. Add the chapter entry under both `"en"` and `"zh"` in `manuscript/book.json` using the **same `slug`** so the language switcher links the two editions correctly.

## 5. Build & Verification

Requires **Python 3.10+** (standard library only). Full PDF build also requires **XeLaTeX** (`ctex` + `EB Garamond`).

```bash
# Fast HTML site preview (outputs to dist/, no LaTeX required)
python scripts/build.py --html-only

# Full build: HTML site + EN/ZH XeLaTeX PDFs (outputs to dist/ and dist/pdf/)
python scripts/build.py
```

After editing `manuscript/`, `templates/`, or `scripts/build.py`, run at least `python scripts/build.py --html-only` (and `python scripts/build.py` when XeLaTeX is available or LaTeX templates changed) to verify there are no parser or rendering errors.

- **Commit Every Revision Locally**: After each completed revision pass (e.g., drafting, logic/prose revision, or English translation + `book.json` publish) passes verification, create a clean local Git commit with a concise conventional message (`feat(manuscript): ...` / `fix(manuscript): ...`) so every edit round stays easy to diff and track. Never `git push` unless explicitly requested, and never stage `.gitignore`d files.
