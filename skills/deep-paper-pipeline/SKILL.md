---
name: deep-paper-pipeline
description: >
  Orchestrates deep academic paper construction: anchors ledger and abstract, dissects sources,
  maps argument architecture, executes grounded drafting, runs hostile review and reflection loops,
  and gates final submission readiness.
concerns: [prose, citations, collaboration, draft-structure, obsidian-markup]
---
# Deep Paper Pipeline Protocol

## Phase 0: Setup and Protocols
- Load protocols matching `concerns` via `.opencode/protocols/INDEX.md`.

## Phase 1: Ingest and Check
1. Determine project name, type (`paper` / `proposal` / `lecture-performance`), and target path `drafts/<type>/<ProjectName>/`.
2. Confirm minimum 2 source notes exist in `/Sources` (or fetch via `.opencode/scripts/arxiv_fetch.py`).

## Phase 2: Processing (State Machine)

### State 1: Ledger, Abstract & Scope Anchor
1. Create `drafts/<type>/<ProjectName>/`.
2. Copy `.opencode/templates/project_ledger.template.md` to `ledger.md`; populate metadata, target venue/CfP, anonymization mode, and thesis.
3. Create `abstract.md` (Title, 200–300 word Abstract, Keywords, Problem Statement, Primary Thesis) and confirm alignment with user.

### State 2: Multi-Tour Source Dissection
1. **Tour 1 (Matrix)**: Extract methodologies, metrics, and taxonomies from `/Sources` into `comparative-matrix.md`.
2. **Tour 2 (Dialectic)**: Audit `/Sources` for empirical strengths, weaknesses, scope limits, and unbacked claims.
3. **Tour 3 (Tension)**: Map theoretical conflicts, complementary bridges, and literature gaps.

### State 3: Argument Architecture & Blueprinting
1. Write `argument-map.md`: Main Thesis → Supporting Claims → Evidence Wikilinks → Counter-Arguments → Rebuttal.
2. Write `outline.md` and `plan.md` mapping chapters to sources, tables, and argument nodes.

### State 4: Grounded Chapter Drafting
1. Draft `chapter-01.md` through `chapter-NN.md` with granular `[[SourceNote#page]]` wikilinks and embedded comparison tables.

### State 5: Adversarial Review & Epistemic Audit
1. Invoke `paper-reviewer` in **Hostile Generalist / Socratic PC** mode on all chapter drafts.
2. Invoke `fact-grounder` to verify citations line-by-line.
3. Write unified feedback to `review.md`.

### State 6 & 7: Iterative Reflection & Revision Loop
1. Write `reflection-cycle-N.md` checking alignment with `abstract.md` and `ledger.md`.
2. If critical issues remain and cycle `< 2`, invoke `delta-integrator` on targeted chapters and return to State 5.

### State 8: The F*ck Slop Pass
1. Run all chapters through `fuck-slop` (`.opencode/skills/fuck-slop/references/tells.md`) to strip passive voice and AI tropes.

## Phase 3: The F*ck Slop Pass
- Audit generated summaries and manifests against `.opencode/skills/fuck-slop/references/tells.md`.

## Phase 4: Submission Readiness Gate & Output
1. Verify **Submission Readiness Gate**: confirm anonymization hygiene (`Double-Blind`), word/page limits, CfP track alignment, and all `ledger.md` gate checkboxes updated.
2. Manifest under `drafts/<type>/<ProjectName>/`: `ledger.md`, `abstract.md`, `comparative-matrix.md`, `argument-map.md`, `outline.md`, `plan.md`, `chapter-01.md`..`chapter-NN.md`, `reflection-cycle-1.md`, `review.md`.
3. Report created paths, chapter/table/source counts, and readiness gate status.
