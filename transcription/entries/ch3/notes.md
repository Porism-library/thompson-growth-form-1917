# Notes: Chapter III, The rate of growth (entry `ch3`)

PDF pages 70–175 (printed 50–155). Written to `source/entries/ch3.ptx`; figures in
`assets/ch3-figure-3` … `ch3-figure-40` (.pdf and .svg); zooms in `zoom/`.

## What was done

- Pass 1: read the OCR text and the page image of every page; manifest in `manifest.md`.
- Pass 2: transcribed the whole chapter, prose from the OCR checked against each page image,
  every italic word, foreign word, formula, table and damaged spot read on a zoom. Every
  number in every table was read on a zoom; where a table's values can be checked by
  arithmetic (differences, sums, ratios) they were, and agree, except where noted below.
- Figures 3–40 cropped from the scan (38 images, two of them full pages). Each has the
  printed caption and a `description` written from the picture. Not redrawn.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Count of displays: 11 on the pages (PDF 93, 111, 117, 131 ×4, 135, 136 ×3), 11 in the file.

## Structure and conventions used

- Unnumbered italic headings → unnumbered-in-print `section`s (PreTeXt numbers them 3.1–3.10);
  text before the first heading → `introduction`. No printed labels exist, so nothing is
  "renumbered" in the sense of the rules. **Renumbered divisions:** none.
- Footnotes on headings (PDF 102, 108, 127) hang on the first words of the section.
- **Small type**: the book sets many paragraphs (and some tables) in small type. They are
  ordinary `p`s, each group preceded by a comment `<!-- Small type in the original: … -->`.
- **Extra vertical space** between paragraphs (no heading) is marked by a comment
  `<!-- The original leaves extra space before the next paragraph. -->`.
- Tables with a printed title → `table` with that title (PreTeXt adds "Table 3.n"); untitled
  run-in tables → bare `tabular`. Footnotes inside a table → `tn` (table notes). Where a title's
  second line carries a footnote (PDF 88, 122) that line is the table's first header row,
  because a title cannot hold a note. Leader dots after row labels are left out. Ditto marks
  (`,,`) are kept.
- A footnote mark printed inside a quotation (PDF 76, 77, 144, 156): the quotation marks are
  written `<lq/>` … `<rq/>` instead of `<q>`, so that the `fn` stays where it is printed.
- Degree signs as `<degree/>` (validation asks for it); `^\circ` inside mathematics.
- Raised decimal point: `·` (U+00B7) in prose and tables, `{\cdot}` in mathematics, as the
  conventions file writes it. The convention is marked unsettled and asks to flag each
  occurrence; there are several hundred (mostly in tables), so this note flags them all at once.
- Volume numbers printed in small capitals are written in lower-case roman (viii, xxv), as the
  survey describes them; likewise "Nov. Org. XLVI" → "xlvi" (PDF 73).
- Page cross-references are `xref text="custom"` to the element on that page: "Table on p. 63"
  and "supra, p. 63" → `ch3-table-stature-weight-span`; "p. 113" → `ch3-p-imbibition`;
  "p. 125" → `ch3-p-tubularia`; "Table, p. 141" → `ch3-table-regeneration-daily`.
- References to other entries: "foregoing chapter" (PDF 72), "preceding chapter" (PDF 118),
  "chapter II" (PDF 167) → `xref` to `ch2`. "Cf. chap. xvii, p. 739" (PDF 115) is printed text
  with `<!-- XREF: ch17, page 739 (PDF 759) -->`. "another chapter" (PDF 115, 171) has no target.
- Verse (Lucretius, PDF 157) → `poem`, two lines; the paragraph continues after it in a new `p`.
- Pages that are wholly a figure or table (p. 67 / PDF 87, p. 86 / PDF 106, p. 122 / PDF 142):
  the page comment stands before the float, which follows the paragraph that runs across it;
  the next page's comment is in that paragraph (each such place has a comment saying so).

## Conventions to add

- Small type: mark with a comment before the paragraphs (as here), unless the reviewers want
  another device.
- Unnumbered printed tables: `table` when the book prints a title, bare `tabular` otherwise;
  notes as `tn`; leader dots omitted.
- Footnote mark inside a quotation: `<lq/>…<rq/>` around the quotation.
- Degree sign: `<degree/>` in text.
- Lower-case roman for small-capital volume and aphorism numbers.

## Kept as printed (checked on zooms: the page prints it so)

- PDF 77: "der Ziel das Wirken zu erforschen" ("der Ziel" for "das Ziel").
- PDF 87, table, Paris, Girls' increment, ages 9 and 10: 4·8, 5·2; the differences of the
  printed heights give 5·2, 4·8 (values swapped). Comment in the source.
- PDF 88, table: the row 12–13 is printed twice (foot of left half, head of right half).
- PDF 93: "(Figs. 2, 3)" for the acceleration curves, which are Figs. 4 and 5; kept, no link.
- PDF 110: "grows more much slowly".
- PDF 126: "it we could believe" ("it" for "if").
- PDF 127, table: "Length of tail (m.)" (mm. elsewhere).
- PDF 129: "warmer regions that our own" ("that" for "than").
- PDF 137: Q₁₀ in the text, Q¹⁰ in the little table below it.
- PDF 148: "regions of the curve (Fig. 33)" — the curve is Fig. 34; linked to Fig. 33 as printed,
  with a comment.
- PDF 149, Fig. 34: the last label of the density axis reads 2000 (the series runs 1000…1080).
- PDF 151, footnote: Bacon quotation opens with a single mark and closes with a double one.
- PDF 153, footnote: "multiplied by something like 10²⁸" (doubling every 22 minutes for 24 hours
  gives about 10²⁰); kept.
- PDF 161, table: the "Logs of do." are printed without a bar over the characteristic (1·78 for
  log ·60); no bar is visible at 600 dpi.

## Damaged marks read at their sensible reading (comment in the source; no question for a person)

- PDF 95 fn: "pp. 126 156", the dash faint or missing → 126–156.
- PDF 101, table: Increment (B), age 7, "5;3" (broken point) → 5·3.
- PDF 103: "whole larv l life" (a not printed) → larval.
- PDF 108 fn: "pp. 36?–404", third digit damaged, most like 9 → 369.
- PDF 111 fn: "+" partly broken; "empirica and" (l and comma missing) → "empirical, and".
- PDF 121, table: March, 0·971 with a speck on the last figure (1616/55³ × 100 = 0·971).
- PDF 123: "long ; t birth" → "long at birth".
- PDF 147: "corr s onds" → corresponds; "expériment le" → expérimentale.
- PDF 151: "dwind ing" → dwindling.
- PDF 166 fn: "Tubula?ia" → Tubularia.
- PDF 174: "(4) … the organism ," — a comma after a space, perhaps a semicolon whose dot did
  not print; kept as a comma. "(5) … temperatu?e." broken r and mark → "temperature,".

## For the reviewer to check

- PDF 147: the Arabic name of the brine-shrimp prints as "loul" (first letter like l or a capital
  I; no descender for J at 500 dpi). Transcribed "loul".
- PDF 87: the sideways table. Rows were aligned by zooms across the whole width; Toronto values
  start at age 5 (height, variability) and 6 (increment), Worcester at age 6. Worth a look.
- PDF 96: the two-row table inside footnote † is given as plain text in the footnote
  ("Months 0 1 2 … ; Wt in gms. ·0 ·04 3 …"), since a footnote cannot hold a table.
- PDF 95, His's table: the values at birth (490 and 500; 18 and 28), joined by a brace in print,
  are given on two lines; the brace is not reproduced.
- PDF 161 table: daily increments printed between the lines of the days are put on lines of
  their own.
- PDF 169: "crushing-claw" is hyphenated at a line end and occurs nowhere else; kept hyphenated.
- PDF 71: the inline "(whose "dimensions" are Space/Time or L/T)" is set in the book with
  large parentheses inside the line; transcribed as text with two inline fractions.
- Figure descriptions are written from the crops at page resolution; values quoted in them are
  approximate readings of the graphs.
- Fig. 24 (PDF 125): a library stamp overlaps the right edge of the diagram; it is in the crop.

## Effort

One session; validation run after each batch of six pages.
