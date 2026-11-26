---
name: fuck-slop
description: >
  Detects and erases statistical fingerprints of AI writing, strips verbose filler and unnecessary passive voice,
  and rewrites text into target register. Use when asked to de-slop, humanize prose, tighten a draft,
  run an anti-slop edit, or polish agent-drafted text before publishing.
concerns: [prose]
---
# F*ck Slop

## Phase 0: Setup and Protocols
- Read protocols matching `concerns` field via `.opencode/protocols/INDEX.md`.
- Load `.opencode/skills/fuck-slop/references/tells.md` for pattern catalog.
- Load `.opencode/skills/fuck-slop/references/voices.md` for genre profiles.
- **Git safety (file edits)**: Before overwriting an existing tracked vault file, stage and commit with message `pre-anti-slop: [[TargetFile]]` (restore with `git checkout -- <file>` if needed).

## Phase 1: Ingest and Check
1. Read the target text. If provided as a file path, read the file (halt and report if missing); if asked for a tightening/trimming pass, record the baseline word count. If inline, accept the text block directly.
2. Establish the target:
   - **Genre and venue**: academic article, tweet, reddit post, LinkedIn, email, blog, docs, marketing. If not stated and not obvious, ask.
   - **Audience and stance**: who reads it, what the author claims. Slop fills the space where a claim should be.
   - **Constraints**: length limits, required citations, house style.
3. If the target is empty or shorter than 10 words, halt.

## Phase 2: Processing (Scan → Diagnose → Rewrite → Loop)

### 2.1: Mechanical Scan
Run every detection pattern from `tells.md` against the text across all six primary diagnostic categories. Apply all categories across any language by matching the underlying rhetorical move (and flag calqued English rhythm or syntax in non-English or translated prose):
1. **Negative parallelism** ("not X but Y" family)
2. **Abstract institutional phrasing** ("operationalize this framework", "modular adaptation across varied topographies")
3. **Plausible completeness / symmetrical triads** ("in City A, City B, and City C")
4. **Broad omnibus claims** ("profound implications for the future of", "intricate interplay")
5. **Unhuman academic vocabulary & puffery** (`grounded in`, `operationalize`, `delve`, `tapestry`, `multifaceted`, `nexus`, `catalyst`, `beacon`, `nuanced`, etc.)
6. **Hedging & throat-clearing**

Report findings as a table: category, count, worst example.

Structural & semantic checks that regex cannot fully catch:
- **Cadence**: flag 3+ consecutive sentences within ±4 words of the same length, paragraphs where every sentence shares the same shape, and **background parcellation** (chained or continuous clipped fragments used as baseline syntax).
- **Orbital argumentation & semantic tautology**: flag paragraphs that circle a claim via metaphors or paraphrases without advancing it with new evidence, mechanics, or qualification, and flag forced synonym cycling for the same concept alongside circular restatements of the same point.
- **Perspective & Plausible Completeness**: flag evenly distributed checklists and triads (e.g. 3 balanced cities/domains) designed for artificial completeness instead of situated human commitment.
- **Formatting**: flag bold scattered through prose, "Term: definition" bullets, headers on texts shorter than 400 words, the tidy intro–three-points–conclusion skeleton.

### 2.2: Rewrite by Meaning
Go finding by finding. Rule: never fix a pattern by paraphrasing the pattern. Fix by deciding what the sentence asserts, then asserting that.

**"Not X but Y" family — three-way triage:**
1. Negation is a strawman → delete X half, assert Y directly with evidence.
2. Contrast is real → name who holds X, say concretely why Y beats it.
3. Sentence asserts nothing → delete the whole sentence.

Banned escape hatches (count as new findings): "less about X than Y", "X matters, but Y matters more", "the real X is Y", "the question isn't X, it's Y", "X? Y.", "— not X, but Y".

**Abstract institutional phrasing & bureaucratic vaporware triage:**
1. Abstract framework hiding missing empirical/computational work (e.g. "We operationalize this framework...") → replace with the literal mechanism, tools, code, or data used (e.g., "We parsed the server logs using pandas...").
2. Vague universal applicability (e.g. "designed for modular adaptation across varied urban topographies") → state the exact physical/institutional context and constraints or cut the sentence.
3. Institutional filler with no concrete action → delete the sentence.

**Plausible completeness & balanced triads triage:**
1. Symmetrical geographic / demographic lists (e.g. "in City A, City B, and City C") → identify the author's primary site and focus. Replace decorative balance with situated specificity and actual empirical friction.
2. Symmetrical domain checklists ("technical, ethical, and organizational dimensions") → cut to the dimensions actually analyzed with distinct data in the text.

**Broad omnibus claims triage:**
1. Inflated universal significance ("profound implications for the future of...") → replace with the concrete finding, effect size, or boundary condition.
2. Uncommitted consensus filler ("speaks to broader questions", "sheds light on the intricate interplay") → state what fails if this finding is ignored, or delete the sentence.
3. Symbolic/cosmic escalation or press-release tone → anchor in concrete facts, friction, or exact scope, or cut.

**Unhuman academic vocabulary & puffery:**
- Replace tokens (`grounded in`, `operationalize`, `interplay`, `multifaceted`, `nexus`, `delve`, `tapestry`, `pivotal`, `crucial`, `beacon`, `catalyst`, `linchpin`, `nuanced`, `holistic`, `underscores`, etc.) with plain words, precise technical nouns/verbs, or direct facts.

**Everything else:**
- Rule-of-three lists: keep the strongest item, cut the rest unless all carry distinct information.
- False ranges ("from X to Y"): if no meaningful midpoint exists, name the two things or cut one.
- Hedged both-sidesing: commit. One opinion, stated, owned.
- Uniform cadence: vary deliberately. Occasional fragments are legal as rare emphasis, never as background parcellation (never chained or baseline syntax).
- Synonym cycling & semantic tautology: repeat the exact canonical term for a concept instead of cycling forced synonyms; delete sentences that merely restate the previous claim in different words.
- Active voice & conciseness: prefer active voice where it clarifies agency (keeping passive voice where the genre profile in `voices.md` expects it). On explicit tightening passes, aim for ≤85% of baseline word count while preserving all core claims, evidence, and citations.
- Low specificity: replace "many companies" / "studies show" with actual names and numbers — only from source text or verifiable research. Never invent specifics. Mark placeholders: `[ADD: which study?]`.
- Stock skeleton: kill throat-clearing openers, summary conclusions, engagement-bait endings.

**Overcorrection is also slop:**
- No fake typos, forced slang, manufactured "voice".
- Never break clean, direct structure or inject fake flaws/synonym swaps to chase AI-detector scores (detectors routinely false-flag clean structured and non-native prose); rewrite by meaning.
- Em dashes not banned. Density is the tell: max ~1 per 150 words, never two in one sentence.
- Do not trade precision for personality in academic text.
- Preserve the author's meaning exactly. Flag factual errors; do not silently fix. Preserve all citations, footnotes, and wikilinks (`[[LinkName]]`) exactly — never delete or alter them during rewriting.

### 2.3: Verify Loop
Re-run the full Phase 2.1 scan on the rewritten text. Fix and re-scan until zero pattern hits and the cadence and perspective checks pass. Cap at 4 passes. If a pattern survives 4 passes, rewrite that sentence from scratch starting from its bare claim.

## Phase 3: The F*ck Slop Pass
- Before delivering, run the verify loop (2.3) on your own output. Confirm the change log and the final text are both clean.

## Phase 4: Output Execution
1. Check the clean text against its genre profile in `references/voices.md`: right length, formality, person, genre-specific tells absent.
2. Read the text aloud. Any sentence you would not say to the actual audience gets rewritten.
3. Deliver: the rewritten text plus a brief change log (categories fixed, counts, verify passes taken).
4. For inline input, return inline. For a vault file, write to the user-specified output path or default to `[Name]_resolved.md` for version safety; overwrite the original file directly only when explicitly instructed and after the Phase 0 git safety check.
