---
name: anti-slop-editor
description: Aggressively edits drafts to strip out passive voice, verbose language, and AI-generated filler words.
concerns: [prose]
---
# Anti-Slop Editor Protocol

## Phase 0: Setup and Protocols
- Read protocols matching `concerns` field. See `.opencode/skills/skill-architect/references/sample-skill.md` for mapping.
- **Git safety**: The vault is tracked by git. Before modifying any file, stage and commit with message `pre-anti-slop: [[TargetFile]]`. If an edit is destructive, restore with `git checkout -- <file>`.

## Phase 1: Ingest and Check
1. Read the target file. If the file does not exist, halt and report the missing path.
2. Count total words in the draft. Record the baseline for the reduction check in Phase 2.

## Phase 2: Processing
1. **Mechanical Pattern Scan**: Scan text against all patterns in `.opencode/skills/fuck-slop/references/tells.md`:
   - Replace unhuman academic tokens (`grounded in`, `operationalize`, `interplay`, `multifaceted`, `tapestry`, `nexus`, `catalyst`, `beacon`, `nuanced`, `holistic`, etc.) with concrete nouns, active verbs, or factual observations.
   - Eliminate negative parallelisms ("not only X but also Y", "it's not about X, it's about Y").
2. **Institutional Vaporware Elimination**: Detect and eliminate abstract institutional phrasing ("We operationalize this framework", "designed for modular adaptation across varied urban topographies"). Replace with the literal mechanism, tools, code, or data used; if no concrete reality exists, delete the sentence.
3. **Situated Grounding vs. Plausible Completeness**: Detect symmetrical checklists and balanced triads ("in Ouro Preto, São Paulo, and Montreal", "technical, ethical, and organizational dimensions"). Force situated human specificity: name the primary site, describe specific friction, or remove decorative balance.
4. **Omnibus Claims Triage**: Strip broad uncommitted claims ("profound implications for the future of", "speaks to broader questions"). Replace with concrete empirical deltas or delete.
5. **Active Voice & Conciseness**: Convert passive-voice sentences to active voice where appropriate without sacrificing academic precision. Remove filler, merge redundant sentences, and eliminate throat-clearing. Target word count ≤85% of Phase 1 baseline as a guideline for efficiency, while strictly preserving core assertions, factual evidence, and citations.
6. **Cadence Variance**: Ensure sentence-length variance: no run of 3+ consecutive sentences within ±4 words of the same length.

## Phase 3: The F*ck Slop Pass
- Run the edited output through the full mechanical verify loop defined in `.opencode/skills/fuck-slop/SKILL.md` and `.opencode/skills/fuck-slop/references/tells.md`. Fix any new findings. Repeat until clean (max 3 passes).

## Phase 4: Output Execution
- For version safety, save the updated draft as a revised file `Drafts/[Name]_resolved.md` or ask user preference on first run. Only overwrite the original file directly if explicitly instructed by the user and after verifying the git safety check has committed any uncommitted changes.
