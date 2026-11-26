# Academic Translation Standards

## 1. Regional Variety Enforcement
Maintain one selected variety across spelling, vocabulary, syntax, and punctuation throughout the entire manuscript.

| Code | Variety | Key Checks |
|---|---|---|
| `es-419` | Latin American Spanish | Neutral academic lexicon (*computadora*/*ordenador* consistent; avoid Peninsular *vosotros* verb forms and Spain-only idioms); standard RAE orthography; double quotation marks `“...”`; decimal point or comma consistent with venue. |
| `es-ES` | Peninsular Spanish | Standard European Spanish academic lexicon; consistent impersonal *se* or target register; RAE punctuation with period outside closing quotation marks. |
| `pt-BR` | Brazilian Portuguese | Acordo Ortográfico de 1990 (BR conventions: *controle*, *fato*, *ciência*, *inteligência artificial*); Brazilian academic syntax (enclisis/proclisis rules, *gerúndio* where natural); double quotation marks `“...”`. |
| `pt-PT` | European Portuguese | Acordo Ortográfico de 1990 (PT conventions: *controlo*, *facto*, *autónomo*); European enclisis defaults and infinitive prepositional constructions (*estar a* instead of gerund); angular quotes `«...»` or venue standard. |
| Other | Target language (`fr-FR`, `de-DE`, `ru-RU`, `zh-CN`, etc.) | Lock orthography, academic register, decimal/thousand separators, and quotation marks in `Glossary_[FileName]_[Lang].md` before translating. |

## 2. Idiomatic Academic Adaptation (Non-Literal Fidelity)
Translate as a specialist scholar writing natively in the target language, keeping 100% of the source's propositions, evidence, and caveats intact:
1. **Recast structure, keep meaning**: Unpack English noun stacks (e.g., *complexity-induced epistemic collapse*, *alignment-as-control approach*), fronted participles, and long prepositional chains into natural target-language syntax (`colapso epistémico inducido por la complejidad`, *enfoque de alineación como control* or equivalent grammatical restructuring) without dropping modifiers.
2. **Match scholarly connectives and modality**: Translate epistemic hedges (*may*, *tends to*, *suggests*, *appears*) and logical operators (*whereas*, *consequently*, *nonetheless*) with exact force. Never turn a tentative claim into a certainty or a strong claim into a hedge.
3. **Preserve authorial voice and cadence**: Retain sharp analytical sentences, rhetorical pauses, and rhythmic contrast between short assertions and longer explanatory periods. Avoid flattening incisive prose into dry bureaucratic phrasing.
4. **Native collocations over dictionary calques**: Select authentic scholarly collocations in the target variety (e.g., *ejercer control*, *plantear una hipótesis*, *someter a auditoría*) instead of word-for-word glosses. Never invent arguments, examples, or citations to sound idiomatic.

## 3. Direct Quotations & Citation Tags
When translating an article containing direct quotations whose published target-language edition is unavailable or unverified, insert the translated quote followed by the venue-required tag inside the parenthetical citation:

- **Spanish (APA)**: `(Autor, año, p. xx, traducción nuestra)` / multiple pages: `(Autor, año, pp. xx–yy, traducción nuestra)`
- **Portuguese (APA)**: `(Autor, ano, p. xx, tradução nossa)` / multiple pages: `(Autor, ano, pp. xx–yy, tradução nossa)`
- **English (APA)**: `(Author, year, p. xx, our translation)`
- **French**: `(Auteur, année, p. xx, notre traduction)`

Rules:
- Keep author surnames, publication years, page numbers, and DOIs identical to the source.
- Check `et al.` placement rules: if the venue forbids `et al.` in running prose (e.g., V!RUS Checklist Item 30), render narrative mentions as `Hubinger y coautores (2024)` / `Hubinger e coautores (2024)` while keeping `(Hubinger et al., 2024)` inside parentheses.
- If the venue mandates original-language footnotes for foreign quotes, attach the verbatim source quote in a footnote prefixed with the venue's label (e.g., `Original en inglés: «...»` / `Original em inglês: "..."`).

## 4. Lossless `.docx` OOXML Workflow
When translating a `.docx` template provided by a journal:
1. Work strictly on a copy of the source `.docx`.
2. Edit `word/document.xml`, `word/header*.xml`, and `word/footer*.xml` using `lxml.etree` and `zipfile` so XML namespaces, paragraph styles, margins, page numbering fields, embedded fonts, and table borders/colors stay intact.
3. Translate text inside existing `<w:t>` runs (or rebuild runs preserving each run's `<w:rPr>` italic/bold/color attributes).
4. Localize metadata strings inside headers/footers (e.g., `English version` -> `Versión en español` or `Versão em português`; `semestre 2 2026` as appropriate) while preserving journal ISSN, URLs, and issue codes.
5. Verify zero Track Changes (`w:ins=0`, `w:del=0`) and verify the output loads cleanly via `python-docx`.
6. If the journal requests red font for specific post-review additions in both source and translation, mark only those specified additions using `<w:color w:val="FF0000"/>` while leaving unaltered body prose and required non-red elements (such as dark-gray tables) in their specified colors.

## 5. Target-Language AI-Slop & Calque Blacklist
Eliminate these high-frequency machine-translation tells during Phase 3:

- **Spanish (`es`) tells**:
  - Excessive *no solo X, sino también Y* / *no se trata de X, sino de Y* (use once intentionally at most; avoid repeating per paragraph).
  - *Cabe destacar / Es importante señalar / Vale la pena mencionar / En última instancia / A fin de cuentas*.
  - *Desempeña un papel fundamental / crucial / clave*, *arrojar luz sobre*, *tejer un tapiz*, *piedra angular*, *cambio de paradigma*, *en el panorama actual*, *a través de una lente metodológica*.
  - Passive calques: *es visto como*, *son utilizados para*, *ha sido demostrado que* -> prefer reflexive passive (*se observa*, *se emplean*) or active subject-verb syntax.
- **Portuguese (`pt`) tells**:
  - Excessive *não apenas X, mas também Y* / *não se trata de X, mas de Y*.
  - *Vale ressaltar / Cabe destacar / É importante notar / Em última análise / Diante desse cenário*.
  - *Desempenha um papel crucial / fundamental*, *lançar luz sobre*, *pedra angular*, *tecer uma tapeçaria*, *mudança de paradigma*, *no cenário atual*.
  - Passive calques: *é visto como*, *são usados para* -> prefer *se*-passive or active voice.
- **Cross-lingual rule**: Avoid literal word-for-word rendering of English gerund tails (`, shaping...`, `, underscoring...`) into clunky Romance participial/gerund clauses; split or restructure into finite clauses.

## 6. Subagent Pairing
When orchestrating translation as a multi-step pipeline, run `academic-translator` in a writer/producer subagent and dispatch `translation-reviewer` in a separate, isolated verifier subagent that reads both the original source and the finished translation side by side.
