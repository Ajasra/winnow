# Translation Review Rubric & Checklist

## 1. Severity Definitions & Release Gate

| Severity | Definition | Release Gate |
|---|---|---|
| **Critical** | Any untranslated translatable text (body sentence, heading, table header/cell, caption, note, or running header outside the glossary whitelist), omitted sentence/clause, hallucinated addition, altered number/percentage/year, mistranslated concept or reversed polarity, broken/missing citation, missing `traducción nuestra` / `tradução nossa` tag on a translated direct quote, corrupted `.docx` XML, or Track Changes left active. | Any `Critical` finding blocks `Publish-Ready` -> Verdict is `Major Revisions Required` (or `Minor Revisions Required` if purely mechanical and ≤2 items). |
| **Major** | Dry word-for-word literalism or wooden translationese, awkward English calques, split translation of a locked term across sections/tables, dialect/variety mixing (`es-419` vs `es-ES` or `pt-BR` vs `pt-PT`), modality drift (*can* -> *must*), or missing AI disclosure section. | Any `Major` finding blocks `Publish-Ready` -> Fix before submission. |
| **Minor** | Punctuation placement around quotes/citations, italicization inconsistencies on foreign words or artwork titles, minor cadence improvements, or non-critical phrasing polish. | Zero `Critical` and zero `Major` findings required for `Publish-Ready`. |

## 2. Programmatic Parity & Coverage Checks (`.docx` / `.md`)
Run a script before reading prose to verify structural parity and 100% translation coverage:
1. **Paragraph & Heading Parity**: Count headings and body paragraphs in source vs. translation; confirm 1-to-1 section numbering (`1`, `1.1`, `2`, `2.1`...). Account explicitly for added sections required by the venue (e.g., translated `Use of Artificial Intelligence`).
2. **Table Parity**: Confirm identical row count and column count; confirm zero empty/dropped cells that had content in the source.
3. **Numeric & Year Parity**: Extract all numbers, percentages, and 4-digit years from both files and diff the multisets. Every discrepancy must be an intentional localization (e.g., spelled-out quantities per Checklist Item 22) or flagged as `Critical`.
4. **Citation & Quote Parity**: Extract all parenthetical citations `(Author, YYYY...)` and quotation blocks `“...”` / `"..."`. Confirm count parity and confirm every translated direct quote carries the required translation tag.
5. **`.docx` Hygiene**: Confirm `python-docx` opens cleanly, `w:ins == 0` and `w:del == 0`, table font/color/border rules match venue requirements, and headers/footers are localized.
6. **Untranslated-Residue Scan**: Scan all non-reference text units (headings, body, table cells, captions, notes, headers/footers) for leftover source-language words, phrases, or labels outside the glossary whitelist (proper names, artworks, acronyms). Confirm zero untranslated sentences or UI/table labels remain.

## 3. Academic False-Friends Watchlist
Inspect these high-risk pairs carefully during bilingual comparison:

| English Source | Trap in Spanish / Portuguese | Accurate Academic Rendering (Context-Dependent) |
|---|---|---|
| *actual / actually* | *actual / actualmente* (= current) | *real / efectivo / de hecho / en realidad* (ES); *real / efetivo / na verdade* (PT) |
| *consistent (with)* | *consistente* (sometimes = thick/solid) | *coherente con / compatible con / uniforme* |
| *pretend* | *pretender* (= intend/claim) | *simular / fingir* |
| *eventually* | *eventualmente* (= possibly/occasionally) | *finalmente / a la larga / con el tiempo* |
| *support (a claim)* | *soportar* (= endure/bear) | *respaldar / sustentar / apoyar* |
| *evidence* | *evidencia* (often = obviousness in ES) | *pruebas / evidencia empírica / datos* (check register) |
| *oversight* | *descuido* (ambiguity: *oversight* = supervision vs omission) | *supervisión / fiscalización / control* (ES); *supervisão / fiscalização* (PT) |
| *agency* | *agencia* (institutional office) | *capacidad de agencia / agencia* (clarify theoretical sense on first use) |
| *alignment* | *alineamiento* vs *alineación* | Lock one form in glossary (`alineación` in AI alignment is standard in ES; `alinhamento` in PT) |
| *argument* | *argumento* vs *discusión* | *argumento / tesis / razonamiento* (never *discusión* = quarrel) |
| *data* | Singular vs plural agreement | Plural in ES (*los datos muestran*) and PT (*os dados mostram*) |
| *biased / unbiased* | *parcial* vs *sesgado* | *sesgado / imparcial / no sesgado* |

## 4. Audit Report Template

```markdown
# Translation Review Report: [FileName] ([SourceLang] -> [TargetLang/Variety])

## Parity & Coverage Dashboard
| Metric | Source | Target | Status |
|---|---|---|---|
| Headings / Sections | | | PASS/FAIL |
| Body Paragraphs | | | PASS/FAIL |
| Table Rows x Cols | | | PASS/FAIL |
| Citations / References | | | PASS/FAIL |
| Direct Quotes Tagged | | | PASS/FAIL |
| Untranslated Source Residue | 0 | 0 | PASS/FAIL |
| Track Changes (`.docx`) | 0 | 0 | PASS/FAIL |

## Terminology Audit
| Source Term | Variants Found | Locations | Canonical Fix |
|---|---|---|---|

## Critical Blockers
- **[Location — e.g. Sec 3.2.1, P35]**: ...

## Major Issues
- **[Location]**: ...

## Minor Polish
- **[Location]**: ...

## Verdict & Ordered Patch Plan
**Verdict:** `Publish-Ready` / `Minor Revisions Required` / `Major Revisions Required`
1. ...
```
