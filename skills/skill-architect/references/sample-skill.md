# Winnow Skill Blueprint

Target `<= 60` lines per `SKILL.md` (move dense tables/specs to `references/`). Multi-phase headings below are recommended for workflows; small utilities may omit phases and `concerns`.

```yaml
---
name: [kebab-case-name]
description: >
  One concise sentence stating what the skill does and when to trigger it.
concerns: [prose] # optional; map keys via .opencode/protocols/INDEX.md
---
```
# [Skill Title]

## Phase 0: Setup
- Load only protocols listed in `concerns` using `.opencode/protocols/INDEX.md`.

## Phase 1: Ingest and Check
1. Validate inputs, paths, and error conditions first.

## Phase 2: Processing
1. List sequential actions with active verbs ("Read", "Scan", "Write", "Compare").
2. Keep non-prose utilities free of unnecessary prose/anti-slop passes.

## Phase 3: Verification (Prose Skills Only)
- For prose-generating skills, scan output via `fuck-slop` or `references/tells.md`.

## Phase 4: Output Execution
- Specify exact output paths, naming conventions, and verification checks.
