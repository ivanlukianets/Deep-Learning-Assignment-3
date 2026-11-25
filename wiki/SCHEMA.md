# Wiki Schema — `Deep-Learning-Assignment-3`

> This file is the **per-project half** of the `project-wiki` plugin: it tells any LLM session how
> this wiki is structured, what the conventions are, and what workflows to follow. The generic
> operation workflows (ingest / query / lint) live in the plugin's `wiki` skill; **where this file
> and the skill defaults differ, this file wins.** It is co-evolved by the team and the LLM — when a
> convention decision comes up during wiki work, settle it and record it here.

- **Schema template version:** 1  *(bump when the plugin ships a new template; on mismatch, add
  missing sections without overwriting this project's evolved conventions)*

## What this wiki is

A persistent, LLM-maintained knowledge base for AI301 Assignment #3 (Kaggle: Ukrainian location
extraction from Telegram posts, micro-F1 over sets of strings): data findings, the gold annotation
convention, model notebooks and their results, audits of the silver train labels, and open
questions. Read by the team and by Claude sessions as project context.

The LLM writes and maintains every page; humans curate sources, direct the analysis, and ask the
questions. Raw sources are immutable — the LLM reads them, never edits them.

## Layout

```
wiki/
├── SCHEMA.md      # this file
├── index.md       # catalog of all pages by category, one line each — updated on every ingest
├── log.md         # append-only operation log (format below)
├── raw/           # immutable sources dropped in by humans (or filed verbatim by the LLM)
└── pages/         # LLM-owned wiki pages
```

Competition data (`data/`, `artifacts/`) is git-ignored and **never** goes into `raw/`; pages cite
data files by name only.

## Page categories

- **Overview** — what the project is, current state.
- **Architecture** — pipeline shape: data → tokenizer → tagger → decoding → metric.
- **Components** — one page per notebook/model: setup, results, known failure modes.
- **Domain concepts** — metric, gold convention, silver labels, domain shift.
- **Decisions** — one page per significant decision (ADR-like): context, decision, consequences, status.
- **Sources** — one summary page per ingested source.
- **Open questions** — gaps the wiki knows it has.
- **Syntheses** — derived analyses filed back from queries (audits, comparisons).

No Integrations category (Kaggle/Drive/HF are tooling, not integrations of a service).

## Page format

- **Filenames:** kebab-case, no date prefix — except source pages: `src-<kebab-title>` with the
  source date in frontmatter.
- **Links:** `[[wikilinks]]` by filename without `.md` (Obsidian-compatible). Link generously in
  both directions; the graph is part of the value.
- **Frontmatter** on every page:

  ```yaml
  ---
  category: <one of the categories above>
  created: YYYY-MM-DD
  updated: YYYY-MM-DD
  tags: []          # optional
  sources: []       # wikilinks to the source pages backing this page's claims
  ---
  ```

- **Conflicts** are marked inline where they sit:
  `> ⚠️ Conflicts: <newer claim> per [[src-x]]; [[src-y]] (older) said <other claim>.`
  Lint passes hunt these down for resolution.

## Log format

`log.md` is append-only, one entry per operation, grep-parseable
(`grep "^## \[" log.md | tail -5` shows the last five):

```markdown
## [YYYY-MM-DD] ingest|query|lint|init | Title
1-3 lines: what happened, which pages were touched, conflicts flagged.
```

Only queries that *filed a page back* get a log entry; read-only queries don't.

## Workflows

The full workflows live in the plugin's `wiki` skill; the local contract in brief:

- **Ingest** — new material lands verbatim in `raw/` first; then a source-summary page, then
  updates to every affected page (integrated into the prose, contradictions flagged, never silently
  overwritten), then `index.md`, then the log entry.
  Ingest style for this project: **discussed one at a time.**
- **Query** — `index.md` first, then the candidate pages; answers cite pages with wikilinks;
  syntheses worth keeping are offered for filing back.
- **Lint** — on request; propose-then-fix, except index/link bookkeeping which is fixed on sight.

## Conventions we've evolved

- `[2026-11-25]` Numbers on a page say whether they come from a run/query that was actually
  executed, from a notebook output, or are an estimate; unverified claims are marked *(hypothesis)*.
- `[2026-11-25]` The gold set has 26 texts, so every gold F1 comes with its error count; one
  error is about ±0.02–0.03 F1.
