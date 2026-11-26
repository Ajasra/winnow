---
name: translation-reviewer
description: Audits a translated academic article (.md or .docx) against its source manuscript, terminology glossary, and target-language journal rules, producing a structured discrepancy report. Use when asked to review, QA, proofread, or verify an academic translation.
concerns: [prose, citations]
---
# Translation Reviewer Protocol

## Phase 0: Setup and Protocols
- Read protocols matching `concerns` field. See `.opencode/skills/skill-architect/references/sample-skill.md` for mapping:
  - `prose` -> `.opencode/protocols/LANGUAGE_STYLE.md`
  - `citations` -> `.opencode/protocols/GROUNDING_CITATION.md`
- Read `.opencode/skills/translation-reviewer/references/review-rubric.md` for severity definitions, programmatic parity checks, false-friend watchlists, and the report template.

## Phase 1: Ingest and Check
1. Locate BOTH the authoritative source manuscript and the translated manuscript (`.md` or `.docx`). Locate `Glossary_[FileName]_[Lang].md` and any venue guidelines if present. Halt if either manuscript is missing.
2. Confirm the declared target language and regional variety (e.g., `es-419`, `es-ES`, `pt-BR`, `pt-PT`).
3. Run a structural parity and full-coverage check comparing source vs. translation:
   - Heading count and section numbering sequence.
   - Paragraph count, table count, and table row/column counts.
   - Numerical figures, percentages, years, and equations/metrics.
   - In-text citation count, direct quotation count, and bibliography entry count.
   - Untranslated-residue scan across every heading, paragraph, table cell, caption, note, header, and footer to confirm 100% of translatable units were translated (outside locked-glossary proper names, artworks, acronyms, and original-language bibliography entries).
   - For `.docx` files: verify `python-docx` opens cleanly, zero Track Changes (`w:ins=0`, `w:del=0`), localized headers/footers, and compliance with venue table formatting rules.

## Phase 2: Processing

### 2.1: Seven-Dimension Bilingual Audit
Compare every unit (title, bilingual subtitle, abstract, keywords, headings, paragraphs, table cells, captions, table notes, headers/footers, AI disclosure, and references) against the source:
1. **Completeness, Coverage & Parity**: Confirm every source clause, caveat, table cell, caption, note, and header is fully translated with zero untranslated residue, zero dropped sentences, zero invented additions, and exact parity on numbers, dates, and citations.
2. **Semantic & Conceptual Fidelity**: Flag mistranslations, false friends, modality shifts (e.g., *may* turned into *will*), softened or exaggerated claims, and broken logical connectors.
3. **Terminology Consistency**: Track every rendering of technical terms, domain concepts, and acronyms across all sections and tables; flag split translations or glossary violations.
4. **Regional Variety & Orthography**: Flag dialect drift, inconsistent spelling, punctuation, quotation marks, and decimal/date formatting.
5. **Idiomatic Academic Register & Anti-Literalism**: Flag both English-shaped calques ("translationese") and dry word-for-word literalism that preserves dictionary words while sounding wooden or unidiomatic. Verify the prose reads like native peer-reviewed scholarship in the target language while retaining all source meaning and authorial rhythm.
6. **Citations, Quotations & Venue Rules**: Verify every translated direct quote includes the required marker (`traducción nuestra`, `tradução nossa`, etc.) and exact page locator; verify `et al.` formatting; verify bibliography integrity and AI disclosure section compliance.
7. **Formatting & Structural Integrity**: Verify italics (foreign terms, artwork/book/journal titles), bold runs, table design, captions, image-text flags, and XML cleanliness.

### 2.2: Compile Audit Report
Organize findings using the rubric template in `.opencode/skills/translation-reviewer/references/review-rubric.md`:
- **Parity & Coverage Dashboard** (source vs. target counts, untranslated-residue count, and Pass/Fail full-translation confirmation)
- **Terminology Audit Table** (`Source Term | Variants Found | Locations | Canonical Fix`)
- **Critical Blockers** (location, source quote, target quote, defect type, exact fix)
- **Major Issues** (calques, dialect drift, terminology splits, citation tags)
- **Minor Polish** (punctuation, micro-cadence, italics)
- **Verdict & Ordered Patch Plan** (`Publish-Ready` | `Minor Revisions Required` | `Major Revisions Required`)

## Phase 3: The F*ck Slop Pass
1. Flag translated AI-slop tells found in the manuscript under Major Issues or Minor Polish using `.opencode/skills/fuck-slop/references/tells.md` and `.opencode/skills/academic-translator/references/translation-standards.md`.
2. Scan the generated audit report itself against `.opencode/skills/fuck-slop/references/tells.md` so every critique is direct, exact, and mechanical.

## Phase 4: Output Execution
- Save the audit report as `Review_Translation_[FileName]_[Lang].md` in the same directory as the translated manuscript.
- Do not silently edit the translated manuscript during a review pass; return the ordered patch plan for `academic-translator` or `delta-integrator` to apply.
