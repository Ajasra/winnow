# DOCX Structural Preservation Rules

Follow these OOXML rules when translating `.docx` manuscripts so journal layout remains intact:

1. **Package-level copying**:
   - Read the source `.docx` as a ZIP archive and copy unchanged parts (`styles.xml`, `numbering.xml`, `theme1.xml`, `fontTable.xml`, embedded fonts, media) byte-for-byte unless a style explicitly carries a language attribute that breaks spellcheck.
   - Edit only `word/document.xml` and localized `word/header*.xml` / `word/footer*.xml` parts using `lxml.etree` (`xml_declaration=True, encoding="UTF-8", standalone=True`) to preserve namespace prefixes (`w:`, `w14:`, `r:`).

2. **Run-level fidelity**:
   - Inspect each paragraph (`<w:p>`) and table cell (`<w:tc>`) run list (`<w:r>`) before replacing text.
   - Preserve run-level properties (`<w:rPr>`): bold (`w:b`), italic (`w:i`), font family (`w:rFonts`), font size (`w:sz`, `w:szCs`), and text color (`w:color`, including red revision highlights such as `FF0000` or orange/gray template accents).
   - When an English phrase spans multiple fragmented runs with identical formatting, consolidate into one clean run with the shared `<w:rPr>` while keeping differently formatted runs (italics, bold, red, superscripts) as separate runs in their exact semantic positions.
   - Preserve `xml:space="preserve"` on `<w:t>` elements containing leading or trailing spaces.

3. **Tables, headers, and integrity checks**:
   - Keep `<w:tblPr>`, `<w:tblGrid>`, `<w:tblBorders>`, `<w:shd>`, and cell margins untouched.
   - Verify zero `<w:ins>` or `<w:del>` Track Changes tags exist in the output.
   - Validate the output file opens cleanly with `python-docx` and confirm paragraph counts, table dimensions, and run count parity against the source document.
