---
name: domain-reviewer-editor
description: Dynamically instantiates a 2-3 persona specialist panel from project context (ledger, outline, Concepts, CfP) to review or edit drafts.
concerns: [prose, citations, collaboration, draft-structure, obsidian-markup]
---
# Dynamic Domain Panel Reviewer & Editor Protocol

## Phase 0: Setup and Protocols
- Load protocols matching `concerns` via `.opencode/protocols/INDEX.md`.

## Phase 1: Ingest and Check
1. Identify target manuscript file (`chapter-*.md` or full draft) and confirm Markdown content. Halt if missing.
2. Inspect the active project's `ledger.md`, `outline.md`, `Concepts/` cards, `/Sources`, and target CfP/venue spec to establish domain scope, canonical terms, and ground truths.
3. Determine execution mode from caller/user: **review-only** (for `winnow-reviewer`) or **review + edit** (for `winnow-editor`; default if unspecified).

## Phase 2: Processing

### 2.1: Dynamic Domain Panel Instantiation & Review
1. Instantiate 2–3 relevant specialist reviewer personas tailored to the project's `ledger.md` and CfP (e.g., *Methods/Empirical Critic*, *Theoretical/Philosophical Critic*, *Venue/Domain Specialist*).
2. Audit the manuscript through each persona for conceptual rigor, operational grounding of domain terminology (never echoing venue buzzwords without mechanism/evidence), and citation accuracy against `/Sources` and `Concepts/`.
3. Compile **Domain Critiques** (per-persona weaknesses) and **Interrogative Queries** (open questions for the author).

### 2.2: Line-by-Line Editing (Only in `review + edit` Mode)
1. Rewrite targeted passages to resolve surfaced critiques while preserving `ledger.md` canonical terms.
2. Tighten technical precision without jargon-stacking (`LANGUAGE_STYLE.md`) and verify exact citation grounding.
3. Wrap all modified or newly written blocks in `== ==` highlight-on-change markup (`OBSIDIAN_MARKUP.md`).

## Phase 3: The F*ck Slop Pass
- Run generated review and any edited prose against `.opencode/skills/fuck-slop/references/tells.md`. Strip puffery, negative parallelisms, and flat sentence cadence.

## Phase 4: Output Execution
- **review-only**: Save report to `drafts/<type>/<ProjectName>/Review_Domain_[FileName].md`.
- **review + edit**: Save report to `Review_Domain_[FileName].md` and highlighted draft to `[FileName]_edited.md` in the project directory; summarize edits and open warnings.
