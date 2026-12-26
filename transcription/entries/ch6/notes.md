# Notes: ch6, Chapter VI, "A note on adsorption" (pp. 277–292, PDF 297–312)

## What was done

- Pass 1: read every page image (PDF 297–312) beside `./scan pagetext`; manifest in
  `manifest.md`. The chapter fills its pages alone: it opens at the top of PDF 297 and
  ends at the foot of PDF 312; ch7 begins on PDF 313.
- Pass 2: `source/entries/ch6.ptx`. Prose from the OCR, checked line by line against the
  page images; every footnote read on a zoom (italic titles, small-capital volume
  numerals, punctuation). Page comments at each printed page. 17 footnotes, 2 figures,
  no displays, no numbered divisions. One small-type paragraph (PDF 302) marked with
  "Small type begins/ends" comments, as ch11 does.
- Figures cropped, not redrawn: Fig. 97 `assets/ch6-figure-1` (`./scan crop 305 24 186 296 112 1`),
  Fig. 98 `assets/ch6-figure-2` (`./scan crop 310 34 140 300 212 2`). Both crops checked by eye;
  each figure has its caption and a `description`.
- Pass 3: `./scan validate` is clean; every reference has its target.
- No macros added to `main.ptx`.

## Counts (PDF page: displays in the scan / in the file)

No page of the chapter sets a formula on its own line: 0 / 0 on every page. One formula in a
line of text: CO₂ (PDF 311).

## Judgments for a reviewer

- **Fig. 97's place** (PDF 305): printed in the middle of a sentence ("…parallel to the axis
  of the | cell, and which may…"). It is placed after the end of that paragraph, which runs
  on to p. 286 (PDF 306). A comment marks the place where it is printed.
- **Footnote inside quotation marks** (PDF 302): printed `"membrane*."`. PreTeXt allows no
  `fn` inside `q`, so the text is `<q>membrane.</q>` with the footnote after the closing mark.
  Comment in the source.
- **Figure labels in captions**: Fig. 97's A, B, C are italic in the caption and are written
  `<em>`; the genus names of Fig. 98's caption (Pleurocarpus, Mesocarpus, Equisetum) are
  italic there and `<em>`, while the same names are roman in the text, as printed.
- **References to Fig. 98 with a panel** ("Fig. 98, 1", "Fig. 98, 2", "Fig. 98, 3", PDF
  309–310): `xref` to the figure with the text "Fig. 98", and the panel number as plain text.
- **Page reference** "cf. p. 247" (PDF 311): to ch5, printed p. 247 (PDF 267), the passage on
  the base of the flagellum and the ridge from which cilia arise (near Figs. 73, 75). Written
  as printed with an `XREF` comment, since ch5 is not yet transcribed.
- **"a previous chapter"** (PDF 304; the interior of the cell, i.e. ch4) and **"our last
  chapter"** (PDF 297, 307; ch5), **"a subsequent chapter"** (PDF 302; spicules): left as
  plain words, as they name no label.
- **Italic Latin and German phrases** (Omne granulum e granulo, omnis cellula e cellula, sui
  generis, Nebenkern, int. al., seq., ibid.): `<em>`, per the standing rule.
- **Article titles** printed in roman in the footnotes are plain text; italic book and journal
  titles (including abbreviations: *Phil. Mag.*, *C. R.*, *Q.J.M.S.*) are `<pubtitle>`.
  Macallum's *Oberflächenspannung und Lebenserscheinungen* (PDF 297, an article in
  *Ergebnisse*) is printed in italic and is a `pubtitle` too.
- **Line-end hyphens** joined following the entry's own spellings: hypothesis, heterogeneous,
  probability, protogonoplasm, substances, etc. Kept hyphenated where the entry hyphenates
  the word mid-line: Gibbs-Thomson, pseudo-adsorption, cell-structures (cf. "cell-structure",
  PDF 298), cell-content (as "cell-form", "cell-sap").

## Faint or damaged marks (kept at the sensible reading, with a comment in the source)

- PDF 299: a dot after "protoplasm" mid-sentence ("protoplasm. always"); not transcribed.
- PDF 300: the mark after "Milner" in the footnote is worn; read as a comma.
- PDF 301: "cf. A Imbert" shows no point after A; read "A." (worn). "musculaire. déduit" and
  "ix. pp." show what look like full stops; read as commas.
- PDF 305: a speck over the c of "Gurwitsch"; the i of "in" in Fig. 97's caption is dotless.
- PDF 307: "Archiv" (footnote): the italic v has the curled form that looks like r ("Archir");
  read "Archiv", as on PDF 300. Worth a glance from a reviewer, but it is the typeface's v.
- PDF 309: the n of "in" ("bulge out in a wide convexity") carries a damaged mark; the
  footnote's "purely" at a line end is followed by a short raised mark, read as "purely
  empirical" (no hyphen) since the word pair does not occur elsewhere in the entry.
- PDF 311: "base of" with a broken f (OCR "oi").

## What looks wrong in the original (kept as printed)

- PDF 302, footnote: "auf mechanischer Wege" (German would want "Wege" with "mechanischem");
  "Oberflächenschichten Z. f. phys. Chem." with no comma before the journal.
- PDF 306, footnote: "LIII, 279–326" without "pp.".
- Running heads on PDF 310 and 312 read "A NOTE OF ADSORPTION" (running heads are not
  transcribed).

## OCR errors corrected from the image (not misprints)

pomted → pointed, vet → yet, mterior → interior, hquid → liquid, tendeney → tendency,
18 → is, eases → cases, itis → it is, veast → yeast, imphes → implies, im → in (twice),
(1.e. → (i.e., sue generis → sui generis, Strasbiirger → Strasbürger, seqg. → seq.,
58–55 → 53–55, the single quotes OCR'd round "Fibrillenkonus" are double on the page.

## Unreadable

Nothing.

## Renumbered divisions

None (the chapter has no divisions).

## Conventions to add

- **Chemical formulae in text** (CO₂, PDF 311): written `<m>\mathrm{CO}_2</m>`.
- **Small-capital volume numerals** in references (xi, iii, xxxiii): lower case, as ch2 writes them.
- **Footnote mark inside quotation marks**: the `fn` follows the closing `</q>`, with a comment.
