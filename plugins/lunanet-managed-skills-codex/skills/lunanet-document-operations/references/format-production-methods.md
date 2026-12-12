# Format Production Methods

## Docs / DOCX
Use semantic styles, real headings/lists/tables, stable pagination where required, accessible links/captions, controlled headers/footers, and render/readback verification. No letterhead/logo/watermark unless explicit instruction or controlling template requires exact approved assets.

## Sheets / XLSX
Preserve native formulas/functions, references, recalculation logic, validation, totals/subtotals, number/date/currency/unit semantics, filters/tables/chips where relevant. Formula preservation is production integrity, not Finance/model ownership. Re-read exact changed ranges and dependent outputs.

## Slides / PPTX
Preserve storyline, hierarchy, readability, density, alignment, element bounds/non-overlap, source/period/unit semantics and editable native objects where applicable. Visual polish cannot override substantive ownership.

## PDF
Treat PDF as derivative/frozen artifact unless authority states otherwise. Verify source fidelity, pagination, clipping/overflow, fonts, images, tables, links, metadata and exact source relationship. Do not imply immutable/WORM properties without evidence.

## Diagrams / charts / visuals
Verify labels, relationships, flow direction, boundaries, legends, source, period, unit/scale and absence of unsupported connections. Keep editable source and derivative relationship clear.

Always perform post-write/readback or render verification appropriate to the actual format.

## Document accessibility

Apply to every formal artifact; apply in full when the audience, contract or applicable authority requires accessible documents. Legal & Compliance determines which accessibility obligation or standard applies (for example a WCAG or PDF/UA level); Design & Product UIUX owns product/UI accessibility. Document owns accessible artifact production.

- Structure: build in the editable master with native heading styles in logical order (no skipped levels), real lists, a document title and, where length warrants, a generated TOC/bookmarks. Do not fake headings with bold or font size.
- Text alternatives: every informative image, chart and diagram gets alt text that states its content or conclusion; decorative items are marked decorative; complex charts/diagrams also get the data or a text summary near the figure.
- Reading order: the logical reading order follows the visual order; no content in floating text boxes, headers/footers or layout tables that a screen reader would skip or read out of sequence.
- Tables: data tables only, with a marked header row (repeated on page breaks), no merged or split cells where a simpler structure works, and a caption or preceding description; never use tables for layout.
- Links and references: descriptive link text; cross-references that still resolve in the derivative.
- Language: set the document language (and the language of any passage in another language) in the master and in PDF metadata.
- Colour and contrast: text and essential graphics meet the required contrast; meaning never depends on colour alone.
- PDF derivative: export as a tagged PDF from the accessible master (do not print to PDF), with title in metadata displayed in the window, embedded fonts and bookmarks from headings; repair tags only in the derivative when the master cannot carry them, and record that the derivative was hand-repaired.
- Verification: run the native accessibility checker on the master and a PDF accessibility checker on the derivative, then spot-check reading order and alt text with a screen reader or the tag tree. Record checker, version, result and open issues. A clean automated check alone does not prove accessibility; unresolved issues are Document findings, and an unresolved obligation question returns to Legal & Compliance.

## AI-assisted transformation fidelity

For AI/OCR-assisted production or conversion, trace material source content to output and inspect numeric values, units, labels, tables, formulas, citations, cross-references and meaning. Use native readback/recalculation and rendering where applicable; preserve editability required by the artifact intent. Identify extraction, transformation and rendering errors separately. Return substantive ambiguity or correction to the source owner. A visually plausible derivative does not prove source fidelity, and a successful export does not prove a usable native master.

## Technical delivery record production

Produce materially required scope, as-built, commissioning/test, operating/maintenance, inventory, runbook and handover records from owner-qualified content. Preserve current artifact identity, revision lineage, resolvable references and the distinction between completion, validation, acceptance and approval. Check whether the receiving owner can locate and use the records without reconstructing missing context. Do not silently alter technical, legal, financial or commercial meaning; return missing substance to its owner.

## Corporate and procurement publication integrity

For corporate profiles, proposals and procurement response material, retain source/claim and asset-permission pointers with their applicable currentness basis. Produce the required editable master and controlled derivatives using the controlling brief/template and approved design input. Verify opening, editing, rendering and export on the required application where material; preserve native text/objects/formulas as required. Use owner-qualified wording and authorized brand/QR assets. Do not hardcode a particular customer, layout, application choice or marketing claim into a universal production rule.

## Multilingual document publishing

Use controlled language variants when the authorized audience or publication need requires them. Identify the canonical source and language relationships, approved terminology/glossary, substantive owners and locale/output constraints. Keep source meaning and approval status distinct from translation and production status; unresolved meaning returns to its substantive owner.

Maintain parallel topic/section relationships, stable references and a visible route for source changes to affected language variants. Apply language-appropriate typography, script support, text direction, punctuation, line breaking and layout expansion/contraction; preserve numeric, date, unit and currency meaning. Check tables, captions, links, cross-references and reading order using the existing materially applicable native-format and source-fidelity methods. Return the required editable variants and controlled derivatives with their source relationship.

Substantive owners validate translation meaning; Legal controls legal meaning/rights, Commercial controls message intent and Design & Product UIUX retains product/UI localization and approved visual intent. Document production does not claim certified-translation authority. Language variants and additional exports are produced only for the actual audience need, without weakening existing AI-assisted transformation or technical/corporate publication integrity.
