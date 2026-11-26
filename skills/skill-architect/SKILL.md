---
name: skill-architect
description: >
  Inventories, creates, audits, refactors, and migrates Winnow skills using lean directory structures.
  Use when asked to create, update, audit, or reorganize agent skills.
concerns: []
---
# Skill Architect

## Standards
- **Lean Budget**: Target `<= 60` lines per `SKILL.md`. Extract dense tables, rubrics, and pattern catalogs into `references/`.
- **Optional Phases**: Use the blueprint in `references/sample-skill.md` for multi-phase workflows; headings and phases are optional for small utilities.
- **No Unnecessary Overhead**: Do NOT force non-prose utility skills (e.g., PDF/citation fetchers, formatters) to load prose protocols or run `fuck-slop`.
- **Single Protocol Router**: Resolve `concerns` via `.opencode/protocols/INDEX.md`. Never duplicate the protocol mapping table inside skills.

## Audit Rules
1. **Single Clear Owner**: Flag and merge skills with overlapping triggers or duplicated workflows.
2. **Zero Project-Spill**: Reject paper-specific titles, venues, examples, or project terms inside `.opencode/skills/` and `.opencode/protocols/`. Move those to project `ledger.md` or project-local `AGENTS.md`.
3. **Role Sync**: When adding, renaming, or removing skills, verify `.opencode/roles/` and `.opencode/agents/` (when present) stay aligned.

## Operations

### Create
1. Validate kebab-case name and confirm no existing skill owns the same trigger.
2. Create `.opencode/skills/[skill-name]/SKILL.md` (`<= 60` lines) with `name`, `description`, and only genuinely needed `concerns` from `.opencode/protocols/INDEX.md`.
3. Put heavy reference material in `references/` and examples in `examples/`.

### Update / Refactor
1. Read `.opencode/skills/[skill-name]/SKILL.md`.
2. Trim bloat to `<= 60` lines by moving tables/specs to `references/`.
3. Apply the three Audit Rules and verify YAML frontmatter (`name`, `description`).

### Migrate Legacy Skills
1. Find flat `.opencode/skills/*.md` files lacking a matching directory.
2. Move each into `.opencode/skills/[skill-name]/SKILL.md` and remove the flat file.

## Output Check
- Verify `SKILL.md` is `<= 60` lines, has valid frontmatter, uses active commands, and passes Zero Project-Spill and Single Clear Owner checks.
- If the skill produces prose or editorial instructions, scan instructions against `.opencode/skills/fuck-slop/references/tells.md`.
