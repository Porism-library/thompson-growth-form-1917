# Notes: ch8, Chapter VIII, The forms of tissues or cell-aggregates (continued)

Printed pp. 346–410, PDF 366–430. Transcribed into `source/entries/ch8.ptx`.

## What was done

- Pass 1: read the OCR text of PDF 366–430 and looked at every page image; manifest in
  `manifest.md`. The chapter has no sections or subheadings (running heads only), so it is
  paragraphs and figures directly in the `chapter`.
- Pass 2: prose from the OCR checked against the page images, page by page; every formula,
  footnote, italic word, German/French quotation and the θ-table read from zooms
  (`transcription/entries/ch8/zoom/`). Page comments `<!-- page N (PDF M) -->` at every page
  start (346–410). All 58 figures (Figs. 136–193) cropped with `./scan crop` and checked by
  rendering the cropped PDF; each has caption and description.
- Pass 3: `./scan validate` on the whole book: clean, every reference has its target.
  No HTML/PDF build (left to worker and reviewer).
- No macros added to `main.ptx`.

## Counts

- Figures: 58 (136–193). Tables: 1 (unnumbered, PDF 381). Footnotes: 20 (PDF 368, 370,
  375, 376, 377, 380, 394, 396, 397→399, 400–401, 402, 404, 405, 406, 407, 408 ×2, 418, 419,
  423).
- Displays (`md`): PDF 373: 1; PDF 380: 2 (one of 3 lines); PDF 381: 4 (3-line, 2-line, two
  single); PDF 384: 4; PDF 388: 8. Total 19, matching the displays on the pages.

## References

- Within the entry: page references "p. 348" (PDF 389), "p. 359" (PDF 392 → Fig. 144),
  "p. 349" (PDF 429), footnote "Cf. p. 369" (PDF 423) are `xref text="custom"` to the
  paragraph/figure on that page.
- To other entries:
  - "our chapter on Adsorption" (PDF 377, 415): `xref ref="ch6" text="custom"`.
  - "p. 289" (PDF 377): `<!-- XREF: ch6, page 289 (PDF 309), ... -->`.
  - "p. 307" (PDF 392): `<!-- XREF: ch7, page 307 (PDF 327), probably ... -->` — the
    construction for the centre of an arc meeting walls at 120°; target not checked.
  - "p. 312" (PDF 401): `<!-- XREF: ch7, page 312 (PDF 332), ... -->` — cells separated by
    droplets; target not checked.
- "M. Robert (l. c. p. 305)" (footnote, PDF 368) is a reference to Robert's work, not to a
  page of this book: left as printed, no XREF.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 383 (p. 363): "qudarant" for "quadrant".
- PDF 413–414 (pp. 393–394): "unless (as we have already seen the space to be cut off …" —
  the parenthesis is never closed. A comment marks it.
- PDF 415 (p. 395): "In Fig. 179 are shewn the successive stages of division" after a
  description (walls 2–5) that matches Fig. 178 (Sedum), not Fig. 179 (Hyacinth). Kept.
- PDF 368 footnote (French quotation): "des stades postérieures", "les premières
  phénomènes" — gender agreement as printed.
- PDF 382 (p. 362): "seven-eights" as printed.
- PDF 381 table, row 36′: the π/4 entry prints "·7851" with a broken last figure; it reads as
  4 like the rest of the column (·7854), so transcribed ·7854 with a comment. Reviewer may
  prefer "·7851" as printed (the figure is a damaged 4, not a 1, at 600 dpi).

## Faint or broken marks (kept at the sensible reading, comment in source)

- PDF 368 footnote: "Il semble" — the l is short and looks like "Ii"; "comme" with worn e.
- PDF 369: "neither" with the r broken ("neithei" in OCR).
- PDF 375 footnote: "Cloisons" with a broken i.
- PDF 386: speck beside the full stop after "0·72".

## Judgments for the reviewer

- **Small type** (PDF 371, "In this figure, we see …"): set as an ordinary paragraph with a
  comment "In small type in the original". No convention exists for small type yet.
- **Footnote moved** (PDF 397): the caption of Fig. 162 has a footnote mark after
  "Pringsheim"; PreTeXt allows no `fn` in a caption, so the note is attached to the text's
  mention "a figure of Pringsheim's" (PDF 399), with comments at both places.
- **Two-paragraph footnote** (PDF 402, Rauber): joined into one `fn` (the German quotation
  was a second paragraph); comment in source.
- **Footnote across pages** (PDF 400–401): joined into one `fn` at its mark on p. 380.
- **Unnumbered lists** "(1) … (2) …" of Sachs's rules (PDF 367) are kept as separate
  paragraphs, as printed.
- **α vs a**: the angle of arc on PDF 384–387 (and in Fig. 150) is α by shape (rounded, no
  stem), distinct from the italic a of the radius in the same lines (RS = a . α/√2).
- **Displays on PDF 388**: "while the area of T = Q = ·3927a²" and the following lines are
  set on their own lines with a gap after the words, so they are displays.
- **Figure widths** are the crop width as a share of the ~295 pt text block.
- **Italic Latin phrases** (ex hypothesi, quod vidit id asseruit, Geometria Situs, Analysis
  Situs, Cit., ibid., seq.) are `<em>`, per the standing rule.
- **"6 b"** (PDF 409, "our type 6 b (Fig. 158)"): printed with a space, b italic (type b of
  the six-cell column); kept so.
- Fig. 184 is referred to as "Fig. 184, 2" though its panels carry no numbers; kept.

## Conventions used / to add

- Used: raised decimal point as `{\cdot}` in mathematics (still unsettled in
  conventions.md); product full stop `\,.\,`; μ, ∝, ⋛ did not occur.
- **Conventions to add**:
  - Decimals in running prose (not in a formula) are written as text with U+00B7 "·"
    (0·318, ·636, 1·345), and in mathematics as `{\cdot}`. Same unsettled question as the
    existing decimal-point rule.
  - "cosec" is `\mathrm{cosec}` (no LaTeX built-in).
  - Small-type passages: an ordinary `p` preceded by `<!-- In small type in the original. -->`.
  - Degrees in figure descriptions written in mathematics (`<m>90^{\circ}</m>`), since the
    validator objects to U+00B0 in text.

## Renumbered divisions

None.
