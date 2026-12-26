# Notes: ch11, Chapter XI, The logarithmic spiral

Printed pp. 493-586, PDF 513-606. File: `source/entries/ch11.ptx`.

## What was done

- Pass 1: read the job, the conventions, the skill's references, the OCR text of every page
  (`./scan pagetext`) and every page image; manifest in `manifest.md`.
- Pass 2: transcribed the whole chapter, from "CHAPTER XI / THE LOGARITHMIC SPIRAL" (PDF 513)
  to "...and another to be rare." (PDF 606). Prose from the OCR checked against the page
  images; every formula, table and doubtful mark from zooms (all in `zoom/`), placed by the
  line positions of `./scan lines` (page pixels = points × 2.083). A page comment marks where
  each printed page begins (p. 558, PDF 578, has no printed number; it is the sideways table).
- Figures: all 71 (Figs. 237-307) cropped with `./scan crop` into `assets/ch11-figure-N`, plus
  the unnumbered square of dots on PDF 530 (`assets/ch11-figure-dots`). Not redrawn.
- Pass 3: `./scan validate` is clean, and every reference has its target.

Contents: an `introduction` and 4 sections; 71 figures; 15 unnumbered tables; 43 footnotes;
41 `md` displays; no macros added to `main.ptx`.

## Renumbered divisions

The four centred italic headings are unnumbered in the original; PreTeXt numbers them:

| printed label | PreTeXt number | xml:id |
|---|---|---|
| The Univalve Shell: a summary. (p. 553, PDF 573) | 11.1 | ch11-univalve-summary |
| Of Bivalve Shells. (p. 561, PDF 581) | 11.2 | ch11-bivalve-shells |
| The Shells of Pteropods. (p. 570, PDF 590) | 11.3 | ch11-pteropods |
| Of Septa. (p. 577, PDF 597) | 11.4 | ch11-septa |

No reference anywhere in this chapter points to these headings. Everything before the first
heading (pp. 493-553) is the chapter's `introduction`.

## Conventions to add

- **Small type** (passages set in footnote-size type within the text, PDF 522, 525, 555-556,
  558, 586): ordinary paragraphs between the comments `<!-- Small type begins (PDF N) -->` and
  `<!-- Small type ends -->`.
- **Unheaded section breaks** (a wide space with no heading): a comment only, "A wide space,
  with no heading, before this paragraph (PDF N)."
- **Raised decimal points** (conventions: not settled): written `·` (U+00B7) in prose and
  table cells, `{\cdot}` in mathematics (`1{\cdot}1804`, `0{\cdot}618`). Every occurrence in
  this chapter follows this; a reviewer's decision can be applied with one search.
- **Unnumbered tables**: a bare `tabular`, with the printed italic table heading as an `em`
  paragraph above it; dot leaders between names and numbers left out (PDF 577, 579).
- **Quotation with a display or footnote inside**: `<lq/>`…`<rq/>` instead of `<q>` (PDF 538,
  540), since `q` may hold neither; where the closing mark is printed inside a display it is a
  `\text{”}` in the display (PDF 540), and where a quotation runs into the next paragraph
  without a closing mark (PDF 540) only `<lq/>` is used.
- **Footnote mark inside a closing quotation mark** (as ch1 did): the `fn` follows `</q>`,
  with a comment (PDF 523, 527, 548).
- **Commas printed without their tails**: this scan often shows a comma as a dot. Where a
  lower-case word follows, it is read as a comma with a comment (PDF 543 "fashion,", 555
  "Dentalium,", 572 "would,", 575 "Cordati," and "Nerita,"); where a capital follows it is kept
  as printed (PDF 519 "GH," — printed with a clear comma before "The problem").

## a and α (conventions: flag each footnote-size case)

Body type: α and a are distinct and were read on zooms throughout. Footnote-size type, read
at 800-900 dpi, flagged here for a reviewer:
- PDF 525 (small-type note): "when α tends to 90°" and every letter after "cot" read as α
  (round, no straight stem); the base of `a^{θ cot α}`, the factor of `a(1 + θ cot α)`, and
  `a′`, `aθ` read as a (straight stem).
- PDF 556 (small-type proof): "the angle α", "as α tends to 0", "cot α" read as α (round,
  tailed); the coefficient in `aε^{θ cot α}`, `aε^{kθ}`, `r/a`, `r₁/a` as a.
- PDF 558 (small-type Blake method): "cot α" — the glyph at this size looks more like a; read
  as α by the conventions' rule that the letter after "cot" is always α.
- PDF 538 footnote ‡: `ε^{2π sin θ cot α}` (α after cot).

## e and ε

Copied per place as the conventions say: lunate ε (`\epsilon`) on PDF 538 fn ‡, 552 (both
displays), 556, 563 ("log ε"), 565 (`(1/λ)² . ε^{2θ cot α}` only), 577, 600; italic e on PDF
553, 557, 561, 563 (displays), 565 (the other displays).

## Judgments a reviewer should check

- **PDF 563, "− log λ − 2π cot α log ε"**: both signs are printed as minus signs, identical at
  1000 dpi. The sense requires "=" (−log λ = 2π cot α log ε; the conventions file quotes it
  so). Kept as printed, with a comment. **Reviewer:** decide whether this is a misprint to keep
  or a broken "=".
- **PDF 583, the two ellipse displays** `x²/a² − 2x/a + y²/b² = 0` and
  `(x − a)²/a² + y²/b² = 1`: the sign before y²/b² looks like a minus with a speck under the
  middle of the bar, i.e. a plus whose upright is broken away; the ellipse requires +, and the
  third display (polar form) prints + with a faint upright. Written +, with a comment.
  **Reviewer:** confirm.
- **PDF 578, the sideways table** (154 entries) was read from rotated text at 600-1000 dpi,
  one θ column at a time; spot checks against α = arccot(log R / (2π sin θ)) agree to a few
  minutes. Two entries differ from the θ = 90° values of the table on p. 534 and were confirmed
  at 1000 dpi as printed: ratio 4·5 → "76 35" (p. 534: 76 32) and ratio 50·0 → "58 6" (p. 534:
  58 5). Ratio 10·0, θ = 20°: "43 5", the 4 blotted. A reviewer may wish to re-read this page.
- **PDF 563, ⋛**: read at 1000 dpi as > over = over <, `\gtreqless`, as the conventions say.
- **PDF 550, "log r = θ log α"**: the last letter has the round, stemless α shape at 800 dpi,
  where the same formula on p. 505 (PDF 525) clearly has a. Kept as α (printed), with a
  comment.
- **PDF 540, closing quotation mark** after `r = (μ − 1)^{2/m}.` is printed inside the
  display; kept there as `\text{”}`.
- **PDF 565, footnote mark** * is printed inside the display after `r²`; written as `\text{*}`
  in the display, with the `fn` right after the display.
- **PDF 522, "Fig. 243 A."** a speck follows the full stop; left out, with a comment.
- **PDF 548, "Historia"**: a speck over the i; read as plain i.
- **PDF 580, "instead of"**: the o is broken and looks like c; written "of", with a comment.
- **PDF 579, Planorbis corneus, θ "90"**: the 9 is broken.
- **PDF 563, table heading "tube,"**: the mark may be a full stop.
- **PDF 600, the mark after `ε^{−4π cot α}`**: faint; read as a semicolon (OCR), could be a
  comma.
- **PDF 584, "law of growth,"**: a stray dot after "law" and a closing mark that looks like a
  single quote; written `<q>law of growth,</q>`.
- **PDF 559, "Grabau, A. H.."**: two full stops printed; kept.
- **PDF 598 fn ‡, "pp 298–310"**: no full stop after pp; kept.
- **PDF 558, "curvature, ρ₁ρ₂."**: printed without a comma between ρ₁ and ρ₂; kept.
- Greek, from 700-800 dpi zooms: εἰδητικοὶ ἀριθμοί (PDF 529), σχηματογραφεῖν (PDF 530).
- French terms checked on zooms: "cyme unipare scorpioide", "cyme unipare hélicoide" (no
  diaeresis printed, PDF 522).
- Line-end hyphens: ordinary words are joined (biologically, continuous, mathematicians,
  circumstances, thickness, ...). Compounds split at a line end were kept hyphenated:
  snail-shell (PDF 518; printed mid-line "snail-shell" on PDF 516), growth-factor (PDF 547;
  also mid-line on PDF 547, "with a slower growth-factor"), and, without a mid-line instance checked,
  mantle-surface (PDF 598), dorso-ventrally (PDF 592), trumpet-shaped (PDF 550).
  **Reviewer:** check the last three. "Nautilus-" / "shell" (PDF 521) is written "Nautilus
  shell", as the chapter prints it elsewhere (PDF 515, 528).
- Small capitals for roman volume numbers written in lower case (ii, xiii, xxviii, ...), as in
  ch1.
- Placement: side-by-side figures (249/250, 251/252, 253/254, 290/291, 293/294) are separate
  `figure`s; figures stand near their pages, sometimes after the paragraph that runs past them.

## Cross-references

- Inside the chapter: "p. 502" → `ch11-p-cyme` (the scorpioid-cyme paragraph); "p. 507" →
  `ch11-p-whitworth`; "page 519" → `ch11-fig-262` (the Turbo table follows it); "p. 522" →
  `ch11-fig-264`; "p. 534" → `ch11-p-p534`; "p. 541" → `ch11-p-p541`; "p. 557" →
  `ch11-p-p557`; "p. 518" → `ch11-fn-13` (the footnote with the turbinate formula). All
  `xref text="custom"` with the printed words.
- Other entries: "on p. 258" (PDF 590) → `<!-- XREF: ch5, page 258 (PDF 278), the passage on
  the unduloid form of small pteropod shells -->`. "Some of these helical forms we have just
  now treated of ... under the subject of Geodetics" (PDF 513) names Chapter X only in words;
  left as text. "in a later chapter" (Transformations, PDF 582) likewise.

## Looks wrong in the original (kept as printed)

- PDF 541, Turbo table: log 41 printed "1·161278" (should be 1·61278).
- PDF 540: `r = (1·389)^{1/2} = 1·1806`; √1·389 = 1·1786.
- PDF 563, table: α = 75° gives λ = e^{−2π cot 75°} = ·186, printed "·234".
- PDF 563: "− log λ − 2π cot α log ε" (see judgments).
- PDF 542, operculum table: third column first distance "·2" (with ratio 2·30 to ·6).
- PDF 560, "Mean 83° 22′" (the OCR read 83° 29′; the page prints 22).
- PDF 578 vs 554: the two discrepancies noted above.

## Effort

One session.
