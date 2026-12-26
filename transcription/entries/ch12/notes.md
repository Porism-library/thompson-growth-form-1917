# Notes: ch12, Chapter XII, The spiral shells of the Foraminifera

Printed pp. 587–611, PDF 607–631. File: `source/entries/ch12.ptx`. The chapter begins with
its heading at the top of PDF 607 and ends with the text of PDF 631; Chapter XIII starts on
PDF 632.

## What was done

- Pass 1: read the OCR (`./scan pagetext 607 631`) beside every page image; manifest in
  `manifest.md`.
- Pass 2: prose from the OCR, checked against the page images line by line; footnotes,
  tables, formulae and doubtful marks read on zooms (in `zoom/`; 600 dpi for the exponent
  on PDF 617, the α on PDF 621, "fortwahrende" on PDF 629, the year on PDF 615). A page
  comment marks where each printed page begins (PDF 616 is a page of figures only: its
  comment stands just before the page-597 comment).
- Ten figures cropped (`assets/ch12-figure-1` … `-10`), each with its printed caption and a
  description; not redrawn. Each crop was looked at afterwards; Figs. 310 and 317 were
  re-cropped wider, the first crops having cut off the right edge.
- Pass 3: `./scan validate` is clean, and every reference has its target. (The first run
  warned about typed ° signs; all are now `<degree/>`.)

Contents: 47 paragraphs, 22 footnotes (`ch12-fn-1` … `ch12-fn-22`), 10 figures, 3 tables
(bare `tabular`s, unnumbered as on the page), 1 display, 1 section. No macros added.

## Structure

- The only heading inside the chapter is the centred italic "*Conclusion.*" (PDF 627). It
  is a `section` (`ch12-conclusion`, title "Conclusion" without the full stop); the 20
  pages before it are the chapter's `introduction`, as the skill says for text before
  the first subdivision.
- Figures set in the middle of a paragraph (308, 310, 314, 315, 317) are placed after that
  paragraph, with a comment where the page has them. Figs. 311–312 (PDF 616, a page of
  figures only) are placed after the paragraph that runs over that page.
- Display count: PDF 617 has one display (V₂ = q(V₀ + V₁) = …), set flush left on its own
  line: an `md` inside its paragraph. No other page has a display. The tables on PDF 613
  (two) and PDF 615 (one) are `tabular`s.

## Cross-references (all written as printed, with XREF comments; none of the targets'
## entries is transcribed yet)

- p. 587 fn (PDF 607) "pp. 255, 463": ch5 p. 255 (PDF 275) and ch9 p. 463 (PDF 483).
  What each page holds is my guess from the context (simple foraminiferal shells; shells
  of foreign particles): marked "probably".
- p. 589 (PDF 609) "p. 463": ch9, PDF 483, probably.
- p. 590 (PDF 610) "p. 440": ch9, PDF 460, probably; "p. 320": ch7, PDF 340, probably.
- p. 592 (PDF 612) "Fig. 304": ch11.
- p. 593 (PDF 613) "p. 518": ch11, PDF 538; "p. 534" (the table of constant angles): ch11,
  PDF 554.
- p. 594 (PDF 614) "p. 539": ch11, PDF 559.
- p. 595, p. 600 (PDF 615, 620) "Fig. 259": ch11 (the survey lists Figs. 259, 260 on PDF
  534).
- p. 599 (PDF 619) "p. 294": ch7, PDF 314, probably.
- p. 604 (PDF 624) "Fig. 87, p. 262": ch5 (Fig. 87 is on PDF 282, which is p. 262).
- p. 605 (PDF 625) "p. 502": ch11, PDF 522 (the helicoid cyme).
- p. 611 fn (PDF 631) "Cf. supra, p. 251": ch5, PDF 271, probably the passage on Bergson.
- References to Figs. 308–317 are `xref`s to the figures of this entry, with the printed
  words as custom text ("Fig. 310, A" for "Fig. 310, A" with a small-capital A).

## Judgments a reviewer should check

- **a / α (conventions: unsettled, flag each occurrence).**
  - PDF 617, "r = e^{θ cot α}": the last letter of the exponent read as α at 600 dpi (an
    open, rounded fish shape with no straight stem), as the convention describes after
    "cot". Written `\alpha`.
  - PDF 621, "the same constant angle (α)": clearly α at 600 dpi (round, open, no stem).
- **e / ϵ (PDF 617):** the base of "r = e^{θ cot α}" has a closed eye and a bar: italic e,
  written `e`.
- **Raised decimal points (conventions: unsettled, flag each occurrence).** Written with
  the character · (U+00B7) in prose and in table cells (·132, 1·323, 1·187, ·088, ·176,
  1·5, 1·26), and as `{\cdot}` inside mathematics (`1:1{\cdot}5`, `\log 1{\cdot}225`,
  `\log 1{\cdot}5`). Occurrences: PDF 613 (both tables, "1 : 1·5", "·088, = log 1·225",
  "·176, = log 1·5", "1·5"), PDF 615 ("1·323", "1·187", fn "1·26").
- PDF 615: "1·187": the final 7 stands a little above the line; read as a displaced type,
  not an exponent (comment in the file).
- PDF 615 fn †: "which = ∛2" and "1 : ∛2": the radical has its bar over the 2; written
  `= \sqrt[3]{2}` and `1 : \sqrt[3]{2}` in `m`.
- PDF 618: "This ratio of 1/(1 + q)": printed so, though the display just above gives
  V₂/V₁ = 1 + q. Kept as printed (the author's wording; not raised as a misprint).
- Tables: the first table (PDF 613) has a two-level head; "F. cylindrica, Fischer" and
  "F. Böcki, v. Möller" each span two columns, and "Breadth (in millimetres)." spans all
  four. The leader dots of the Triloculina table (PDF 615) are written as two `ellipsis`
  elements, as the page shows "... ...". The "Log. of mm." row gives mantissae; all eight
  agree with log₁₀ of the breadths above them, and the differences agree too.
- Footnote marks inside quotations: PDF 624 "Globigerina*." and PDF 626 "'species.'†"" are
  printed inside the closing quotation marks; PreTeXt allows no `fn` in `q`, so each `fn`
  follows the `q`, with a comment.
- Genus names are printed in roman in the text (Orbulina, Globigerina, Fusulina,
  Pulvinulina …) and kept roman; binomials printed in italic (Rhabdammina linearis, R.
  discreta, F. cylindrica, Pulvinulina menardi, Amoeba proteus, A. radiosa, A. limax) and the
  captions' names are `em`.
- Italic book and journal titles in footnotes are `pubtitle`; "ibid.", "op. cit.",
  "supra" are `em`. Article titles printed in roman are plain. Small-capital volume
  numerals written in lower case (lxxiv, i, xxiv, iii, xlvi, vii, iv, xxv, xxxiv, xlix,
  xiii, vi, xxvi), as ch1 and ch10 do.
- The German, French and Latin words keep their spellings as printed: "variiren",
  "räthselhaft", "Bevorzügung", "Verwandschaft", "orientirte Adsorption".
- Line-end hyphens joined: multilocular, Radiolaria, foraminiferal, thickness,
  symmetrically, Foraminifera, arrangement, particularly, determined, continued,
  conceived, transverse, fluctuation, determination, perceptibly, precisely,
  proportionality, successive, overlapped, distinctive, discrepancies, heterogeneity,
  continuous, recognise, perpetuation, primeval, consanguinity, geographic, conformation,
  appropriate, cyclocentric (fn), advantageous (fn), Kohlenkalks (fn), Radiolaria.
  Kept hyphenated: "fan-shaped" (PDF 626; compound like "crozier-shaped", printed
  mid-line), "sea-water" (PDF 619; the entry prints "sea-weed", "sea-bottom" mid-line),
  "that is" (PDF 613, "whorls—that" split after the dash, no hyphen).

## Faint or broken marks kept at their sensible reading (comments in the file)

- Commas printed as dots: PDF 609 fn ("Orbitolites, we"), PDF 612 ("(Fig. 308), whereas",
  "as permitted, or as", fn "chambers, or the"), PDF 617 ("appear to shew, would"), PDF 619
  ("first, has arisen", "instance, by the"), PDF 622 ("spirals, and we"), PDF 625
  ("(Fig. 317), we", "regularity, we"), PDF 626 fn ("Foraminifera, had"), PDF 629 fn
  ("gesagt, gerade").
- PDF 610 fn *: the page shows "Bénard, H , … (8), xxiv. 1901. Cf" (no stop after H, a
  faint dot after xxiv, no stop after Cf; the i of Chimie broken). Written "H.,", "xxiv,
  1901. Cf." with a comment.
- PDF 613 fn: the r of "russischen" is broken.
- PDF 629 fn ‡: the closing quotation mark after "love to be." is smudged.
- Specks left out: PDF 611 ("the radiolarian", speck before r), PDF 624 fn (before
  "Orbulina"), PDF 625 ("in the", a comma-like speck before "the"), PDF 627 ("and again."
  followed by a stray dot; "ice-barrier of", a dot after "barrier").

## OCR errors corrected (the page is right)

"eases"→"cases", "unitated"→"imitated", "caleareous"→"calcareous", "revolut@on"→
"revolution", "Wathem."→"Mathem.", "iiber"/"tiber"→"über", "Hiiutungsprogression"→
"Häutungsprogression", "Afiliolina"→"Miliolina", "8-5"→"3–5", "Vextularia"/"7."→
"Textularia"/"T.", "chanibers"→"chambers", "le"→"line", "cyime"→"cyme", "Pencroplis"→
"Peneroplis", "Hach"→"Each", "structyral"→"structural", "biogenelisches"→
"biogenetisches", "Festigheitssteigerung"→"Festigkeitssteigerung", "behleve"→"believe",
"1s"→"is", "hiologist's"→"biologist's", "Chollenger"→"Challenger", "Titbinger"→
"Tübinger", "rithselhaft"→"räthselhaft", "Gertistbildung"→"Gerüstbildung", "Miller"/
"Maller"→"Möller", "Auistellung"→"Aufstellung", "Orbualina"→"Orbulina", "Of."→"Cf.",
"Jn"→"In", "18S4"→"1884", "30+"→"304", "tvpical"→"typical", "és"→"is", "Tt"→"It",
"nucroscopiques"→"microscopiques", "sareode"→"sarcode", "cylindvica"→"cylindrica",
"jp"/"inp»"→"in μ", "@Orb."→"d'Orb.", "Kalkschale" etc. as on the page.

## Looks wrong in the original (kept as printed; each confirmed on a zoom)

- PDF 615 fn †: "Arch. f. Entw. Mech. xxxiv p. 680, 1813." The year is printed 1813
  (volume xxxiv is of 1912–13); kept, with a comment. The comma after "xxxiv" is also
  missing on the page.
- PDF 629 fn †: "eine fortwahrende Auslese": no umlaut on the a (600-dpi zoom); kept, with a
  comment.
- PDF 630 fn: "leider an Anfang" (one would expect "am"); kept as printed.

## Renumbered divisions

None. (The section "Conclusion" is unnumbered in the original; PreTeXt numbers it 12.1.)

## Conventions to add

- Raised decimal point: this entry writes · (U+00B7) in prose and table cells, `{\cdot}`
  in mathematics. The book should settle one rule.
- Degree signs in prose: `<degree/>` (validation warns on a typed °).
- A chapter's text before its first italic subheading goes in `introduction`, the
  subheading becoming a `section`.
- Unnumbered, uncaptioned tables are bare `tabular`s (valid, and no "Table" number added).
- Figures are cited as `xref` with `text="custom"` and the printed "Fig. N" (ch10's
  practice).
