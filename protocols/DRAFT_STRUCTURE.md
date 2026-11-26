# Draft Structure Protocol

## Directory Layout

Every writing project lives in a subfolder of `drafts/` keyed by type:

```
drafts/
  paper/<ProjectName>/
  essay/<ProjectName>/
  post/<ProjectName>/
```

## Required Files Per Project

| File | Purpose |
|------|---------|
| `ledger.md` | Project metadata, target venue/CfP, deadline, anonymization status, canonical terms lock, and gate matrix (`< 80` lines; copied from `.opencode/templates/project_ledger.template.md`). |
| `outline.md` | Hierarchical structure: parts, chapters, sections, subsections. Ordered by logical flow. |
| `plan.md` | Writing strategy: thesis statement, key arguments, source mapping, target audience, estimated scope. |
| `chapter-NN.md` | One file per chapter. NN = zero-padded chapter number matching outline order. |

## Naming Rules

- `<ProjectName>`: kebab-case, no spaces. Example: `the-death-of-epistemology`
- Chapter files: `chapter-01.md`, `chapter-02.md`, ...
- `ledger.md`, `outline.md`, and `plan.md` filenames are fixed — never renamed.
- Type folder: lowercase, singular (`paper`, `essay`, `post`).
- If a project type does not exist under `drafts/`, create it.

## Chapter File Convention

Each `chapter-NN.md` opens with its title as an H1. Cross-reference source cards using `[[SourceName]]` wikilinks. If a chapter references other chapters, use `[[chapter-NN]]` wikilinks.

## Post-Project Invariants

- Every project folder must contain at minimum `ledger.md`, `outline.md`, and `plan.md` before any chapter drafting begins.
- `ledger.md` must stay `< 80` lines and remain the single source of truth for venue CfP, anonymization, canonical terms, and gate status.
- No chapter file may be drafted before its corresponding entry exists in `outline.md`.
- The `plan.md` must list every source from `/Sources` that the project will draw upon.

## Journal & Compiled-Manuscript Sync

- **Source-to-Compiled Directionality:** Always treat `abstract.md`, `chapter-NN.md`, and `references-draft.md` as canonical sources and compile the single-file manuscript forward from them. Never overwrite a chapter file from a compiled manuscript without explicit author confirmation; preserve `==...==` highlight-on-change markup in `chapter-NN.md` while keeping the compiled file highlight-free, and repair cross-references (`§`, `Chapter N`, `Figure N`) across all affected chapters immediately.
- **Checklist-Gated Minimal Passes:** For late-stage polish on an author-reviewed draft, write a numbered edit checklist (`[ ]` checkboxes with exact Before/After diffs) first and execute step by step with author sign-off rather than applying sweeping rewrites.
- **Earned Personal Openings:** Do not open academic articles with CV or travel biography that does no structural work later. Keep personal premises only when later sections actively test or pay them off.
- **Journal Headings & Equations:** Match venue heading conventions (e.g., unnumbered headings, "section" rather than "Chapter" in running prose). Keep LaTeX in Markdown for Pandoc/Word conversion, never place inline formulas inside headings, use upright subscripts for physical constants (e.g., `k_{\mathrm{B}}`), and match venue equation numbering (e.g., `\tag*{[1]}`).

## 3-Horizon Multi-Chapter Workflow

To prevent context blow-up and cross-chapter drift during long-form drafting and revision:
- **Horizon 1 (Local Chapter / Source Subagent):** Delegate heavy `/Sources` scans, citation audits, and single-chapter drafting passes to focused subagents that return concise deltas (changed claims, new terms, open conflicts) rather than raw dumps.
- **Horizon 2 (Adjacent Seams & Compiled Mirror):** Before and after editing `chapter-NN.md`, verify transitions with `chapter-(N-1)` and `chapter-(N+1)`, check shared examples/terms/figure numbers, and sync the compiled manuscript.
- **Horizon 3 (Whole-Paper Spine):** Keep the coordinator anchored on `abstract.md`, `plan.md`, and any paper-scoped `AGENTS.md`. Run a whole-manuscript flow, voice, and alignment check after multi-chapter passes.
