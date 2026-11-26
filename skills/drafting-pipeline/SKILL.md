---
name: drafting-pipeline
description: >
  Orchestrates the writing lifecycle for essays, blog posts, and lightweight drafts:
  scaffolding, outlining, chapter drafting, review, and revision.
  Routes rigorous academic/conference papers to deep-paper-pipeline.
concerns: [prose, citations, collaboration, draft-structure]
---
# Drafting Pipeline Protocol

> **Routing Note**: For rigorous academic, journal, or conference submissions requiring multi-tour source dissection, argument mapping, and submission-gate checks, use `deep-paper-pipeline` instead. Keep `drafting-pipeline` for lighter essays, posts, and exploratory drafts.

## Phase 0: Setup and Protocols
- Load protocols matching `concerns` via `.opencode/protocols/INDEX.md`.

## Phase 1: Ingest and Check
1. Determine project type (`essay`, `post`, or light `paper`) and kebab-case `<ProjectName>`.
2. Check if `drafts/<type>/<ProjectName>/` exists (ask whether to resume or start fresh). Confirm thesis with user.

## Phase 2: Processing (State Machine)

### State 1: Scaffold
1. Create `drafts/<type>/<ProjectName>/`.
2. Copy `.opencode/templates/project_ledger.template.md` to `ledger.md` and populate title, type, and thesis.
3. Create `outline.md` (`# Outline`) and `plan.md` (`# Plan` with thesis and type). Report paths.

### State 2: Outline
1. Invoke `outliner` to populate `outline.md` and `plan.md` from `/Sources` and user input.
2. Confirm outline with user before drafting.

### State 3: Draft
1. For each chapter in `outline.md`, invoke `chapter-writer` in order and pause for user feedback.
2. Re-invoke `chapter-writer` if revisions are requested.

### State 4: Review
1. If user wants peer review, invoke `paper-reviewer` on the complete draft.
2. Save output to `drafts/<type>/<ProjectName>/review.md`.

### State 5: Revise
1. If `review.md` exists and user approves revisions, invoke `delta-integrator` across chapters and review notes.

## Phase 3: The F*ck Slop Pass
- Run every chapter through `fuck-slop` (target register: `essay` or `blog post`) and scan against `.opencode/skills/fuck-slop/references/tells.md`.

## Phase 4: Output Execution
- Manifest under `drafts/<type>/<ProjectName>/`: `ledger.md`, `outline.md`, `plan.md`, `chapter-01.md`..`chapter-NN.md`, and optional `review.md`.
- Report created files, chapter count, estimated word count, and cited sources.
