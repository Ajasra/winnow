---
name: academic-translator
description: Translates academic articles, critical essays, and formatted manuscripts (.md or .docx) into a specified target language and regional variety while preserving structure, terminology, citations, and formatting. Use when asked to translate a paper, essay, or journal manuscript into another language.
concerns: [prose, citations]
---
# Academic Translator Protocol

## Phase 0: Setup and Protocols
- Read protocols matching `concerns` field. See `.opencode/skills/skill-architect/references/sample-skill.md` for mapping:
  - `prose` -> `.opencode/protocols/LANGUAGE_STYLE.md`
  - `citations` -> `.opencode/protocols/GROUNDING_CITATION.md`
- Read `.opencode/skills/academic-translator/references/translation-standards.md` for variety rules, citation tags, OOXML `.docx` handling, and target-language anti-slop patterns.

## Phase 1: Ingest and Check
1. Validate that the authoritative source manuscript (`.md` or `.docx`) exists. Halt if missing.
2. Verify required parameters before translating; ask the user if any are omitted:
   - Target language and regional variety (e.g., `es-419`, `es-ES`, `pt-BR`, `pt-PT`, `fr-FR`, `de-DE`, `ru-RU`, `zh-CN`).
   - Venue constraints: citation style (APA, ABNT, Chicago), direct-quotation translation tag (`traducción nuestra`, `tradução nossa`, `our translation`), original-language footnote requirement, red-text change-marking rules, and AI disclosure section title.
3. Inventory every structural unit in the source:
   - Title, translated/bilingual subtitle block, author metadata, abstract, and keywords.
   - Numbered headings, body paragraphs, footnotes, tables (headers, cells, captions, notes), and figure captions (flag any embedded text inside images or charts requiring external re-export).
   - Direct quotations with page/slide locators, in-text citations, headers/footers (`.docx`), bibliography entries, and proper names/artworks/systems to leave untranslated.

## Phase 2: Processing

### 2.1: Terminology Lock
1. Extract all technical terms, theoretical concepts, authorial coinages, acronyms, and untranslatable proper nouns into a glossary table (`Source Term | Target Term | Category | Rule`).
2. Save the glossary before drafting body prose.
3. Enforce strict 1-to-1 consistency for every locked term across headings, abstract, keywords, prose, tables, captions, and running headers.

### 2.2: Faithful Structural Translation
1. Translate section-by-section with full semantic equivalence: zero additions, zero omissions, zero softening or inflation of claims, and exact preservation of numbers, percentages, years, and citations.
2. Reject dry word-for-word literalism. Recast English-shaped syntax, stacked noun modifiers, passive chains, and prepositional calques into idiomatic academic prose native to the chosen regional variety—preserving every claim, qualifier, logical connector, and authorial cadence as if originally written by a scholar in that language.
3. Translate author-rendered direct quotations accurately and append the required citation marker (e.g., `(Autor, año, p. xx, traducción nuestra)` or `(Autor, ano, p. xx, tradução nossa)`). Add original-language footnotes if required by the venue. Never invent wording from unverified published translations.
4. Keep bibliography entries in `References` in their original publication languages. Translate only the section heading and editorial role labels per target style rules; keep titles, journals, DOIs, and URLs verbatim.
5. Preserve formatting semantics: italicize non-naturalized foreign terms, book/artwork titles, and journal titles; preserve bold emphasis and exact section numbering.
6. For `.docx` manuscripts, copy the source `.docx` and modify XML directly via `lxml.etree` and `zipfile`. Preserve styles, margins, headers/footers, embedded fonts, table styling, and zero Track Changes. Never overwrite the source `.docx`.
7. Add or update the venue's AI disclosure section (e.g., `Uso de Inteligencia Artificial`, `Uso de Inteligência Artificial`) listing exact applications used, their roles, and human author responsibility.

## Phase 3: The F*ck Slop Pass
- Scan the full translation against `.opencode/skills/fuck-slop/references/tells.md` and the target-language anti-slop and calque checks in `.opencode/skills/academic-translator/references/translation-standards.md`.
- Replace translated LLM filler, bureaucratic calques, and uniform sentence lengths while keeping full semantic equivalence with the source.

## Phase 4: Output Execution
- Write `Glossary_[FileName]_[Lang].md` in the manuscript directory.
- Write `[FileName]_[Lang].md` and/or `[FileName]_[Lang].docx` in the manuscript directory.
- Recommend running `translation-reviewer` in a separate pass or isolated verification subagent before submission.
