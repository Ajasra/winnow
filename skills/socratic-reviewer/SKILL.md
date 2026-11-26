---
name: socratic-reviewer
description: Evaluates a draft paper or chapter from the perspective of an aggressive, rigorous academic peer reviewer.
concerns: [citations, collaboration]
---
# Socratic Peer Reviewer Protocol

## Phase 0: Setup and Protocols
- Read protocols matching `concerns` field. See `.opencode/skills/skill-architect/references/sample-skill.md` for mapping.

## Phase 1: Ingest and Check
1. Read the target draft. If the file does not exist, halt.
2. Confirm the file is a draft paper or chapter (not a source card or config). Warn if the format is ambiguous.
3. If a venue CfP or submission-category spec exists nearby, read it to calibrate cut risk.

## Phase 2: Processing
1. Evaluate the draft against five criteria:
   - **Methodological Rigor**: Are methods described and reproducible? Do logical leaps exist from data to conclusion?
   - **Clarity of Hypothesis**: Is the core thesis stated plainly, or buried under jargon?
   - **Citation Validity**: Are assertions backed by citations, or presented as self-evident?
   - **Structural Soundness**: Does the argument flow from premise to conclusion without gaps?
   - **Program Committee Cut-Pass (Hostile Generalist)**: Read as an exhausted committee member outside the author's niche triaging 80 submissions in two hours. Flag chair-buzzword flattering, macro-theme drift, unverified conceptual overclaiming under double-blinding, and high-friction live staging promises.
2. Draft the review report with these sections:
   - **Summary of the Work**: what the draft claims to achieve (≤3 sentences).
   - **Major Concerns**: fundamental flaws in logic, structure, or methodology.
   - **Minor Concerns**: grammar, missing references, formatting issues.
   - **Interrogative Questions**: 3–5 hard questions the author must answer during defense or revision.
   - **Reasons to Cut (Mandatory)**: At least 3 concrete reasons a committee would reject this submission. Never award numeric hype scores (e.g., `10/10`) or unqualified `"Strong Accept"` verdicts.

## Phase 3: The F*ck Slop Pass
- Run the review report through the mechanical scan in `.opencode/skills/fuck-slop/references/tells.md`. Fix any findings. Reviewer language must be direct, not puffed.

## Phase 4: Output Execution
- Save the review to `Drafts/Review_[DraftName].md`.
