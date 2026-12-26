# Notes: ch17, Chapter XVII (printed pp. 719–777, PDF 739–797)

## What was done

- Pass 1: read every page image of PDF 739–797 beside the OCR (`./scan pagetext`); manifest in
  `manifest.md`.
- Pass 2: the whole chapter written into `source/entries/ch17.ptx`: prose from the OCR, checked
  line by line against the page images (several OCR misreadings corrected: "better sight" →
  "better insight", "im" → "in", "Axistotle" → "Aristotle", "Fig. 36+" → "Fig. 364", etc.);
  every formula, table and doubtful mark read from zooms (`transcription/entries/ch17/zoom/`).
  57 figures (Figs. 352–408) cropped into `assets/ch17-figure-N.{pdf,svg}`, each with its printed
  caption (empty where only "Fig. N." is printed) and a description.
- Pass 3: `./scan validate` is clean ("references: every one has its target").
- Page comments `<!-- page N (PDF M) -->` at every printed page; pp. 766–767 (PDF 786–787) carry
  only Fig. 402 and its caption and are marked so.
- No displayed formulae in this chapter (every formula is set in the line), so there is no
  display count to match. There are 3 unnumbered tables (PDF 754, 759, 763).

## Cross-references

- "our opening chapter" (PDF 741) → `xref` to `ch1`; "our last chapter" (PDF 790) → `ch16`;
  "Chap. III" (PDF 795) → `ch3`.
- Page references to other entries, left as printed with XREF comments:
  - "Cf. *supra*, p. 714" (footnote, PDF 747) → `ch16, page 714 (PDF 734)`.
  - "(p. 236)" (PDF 768) → `ch5, page 236 (PDF 256)`, probably the denticulate margins of
    campanularian calycles (not checked on that page).
  - "p. 553" (PDF 769) → `ch11, page 553 (PDF 573)`: checked; Blake on the symmetrical distortion
    of fossil shells.
  - "Chap. III, p. 98" (PDF 795) → `ch3, page 98 (PDF 118)`, the length-weight coefficient.
- Page reference inside this entry: "(cf. Fig. 358, p. 731)" → `xref` to `ch17-figure-358`.
- Panel references "Fig. 4", "Figs. 3 and 6" (meaning panels of Fig. 369) and "Fig. 2", "Fig. 3"
  (panels of Fig. 370) are custom-text `xref`s to the whole figure.

## Renumbered divisions

None (the chapter has no divisions).

## Looks wrong in the original (kept as printed; each confirmed on a zoom)

- PDF 740: "axiom, *Ignorato motu, ignoratur Natura.*”" — a closing double quote with no opening
  one. Written with `<rq/>`.
- PDF 741, footnote: "(Cf. *Creative Evolution*, p. 21, “...treatment.”" — the parenthesis is
  never closed.
- PDF 743, footnote: "*Hist of Elem. Mathematics*" — no full stop after "Hist".
- PDF 763, table: the fourth value of y′ (*Sapphirina*) is printed **3**, between 7 and 23;
  read at 600 dpi. Probably a misprint (13?), kept.
- PDF 768: "Fig. 474 represents precisely the same outline" — misprint for Fig. 374; written as
  a custom `xref` to Fig. 374 with the printed text "Fig. 474".
- PDF 778: "Figs. 388—393., Here" — full stop and comma both printed.
- PDF 762: "*F*(*e*^*x*, *y*₁) = 0, where *x*₁, *y*₁ are oblique co-ordinate axes" — the formula
  has *e*^*x* while the sentence names *x*₁; kept as printed (the text before speaks of
  logarithmically decreasing interspaces, so *e*^*x* may be meant).
- PDF 788: "Mr Gerard Heilmann" here, "Mr Gerhard Heilmann" on PDF 777; both kept.
- PDF 788: footnote † (Zittel, *Grundzüge d. Palaeontologie*, p. 463, 1911) has **no † mark in
  the text** of the page (searched on zooms of the whole page). **Reviewer check:** I hung the
  footnote after "(Equidae or Palaeotheriidae)" as its probable place, with a comment.

## Faint or broken marks (kept at the sensible reading, with a comment in the source)

- Commas printed as points with no visible tail (this printing loses comma tails often):
  "The alimentary canal," (PDF 757), "sharp-snouted," (772), "the tapir," (780), "double
  curvature," (781), "gaps than these," (783), "rhinoceros," (783), "the difference," (785),
  "Cope," and "*Pp*," in the Fig. 402 caption (787), "Fig. 358, p. 731" (785).
- A speck after "the arched" at a line end (PDF 773), and a raised dot between "very" and
  "important" (PDF 790): not transcribed.
- Missing or broken letters: "Archaeop eryx" and "Pro ohippus" (PDF 788) are written
  *Archaeopteryx* and *Protohippus*, with comments.

## Judgments for the reviewer

- **Small type** (PDF 748, the paragraph on fossil deformation, "We are dealing in this
  chapter..."): marked only by a comment `<!-- Original: the next paragraph is set in small
  type. -->`; the conventions do not say how small type is marked.
- **Wider spaces** between groups of paragraphs (no headings) are marked by comments only.
- **Small-capital roman numerals** in citations (volume numbers: "Edin. L", "xlix", "iii",
  "xiii", "vi", "i", "lxxxi", "xlviii", "xxi", "xlvii") are written in lower case, as the survey
  describes them ("Volume numbers in citations are lower-case roman"). The first footnote's
  "L" (vol. 50 of *Trans. Roy. Soc. Edin.*) is therefore "l", which may read as a letter; a
  reviewer may prefer another form.
- **Raised decimal point** (convention not settled): the only occurrences are in the table on
  PDF 754 (28·5°, 21·5°, 51·1°), written `28{\cdot}5^\circ` as the conventions' LaTeX column
  gives. Flagged as the conventions ask.
- **e / ϵ**: PDF 750 prints a lunate ϵ in "for *y* we substitute ϵ^*y*", "*x* becoming ϵ^*x*,
  while *y* becomes ϵ^*y*" (zoomed: open curve with middle stroke); PDF 762 prints an ordinary
  italic *e* in *F*(*e*^*x*, *y*₁). Copied as each shows.
- **Fig. 402** spans two pages (PDF 786, 787) under one caption: one `figure` holding a
  `sidebyside` of the two page crops (`ch17-figure-402`, `ch17-figure-402b`); the original sets
  them on facing pages, one above the other in reading order.
- **Footnote marks inside quotations** (PDF 746 "‘defect*.’”", 747 "“character*.”", 748
  "“species†.”"): PreTeXt allows no `fn` inside `q`, so the footnote follows the closing quote;
  recorded in a comment at each.
- **Fechner footnote** (PDF 797) has two paragraphs; `fn` holds no `p`, so they are joined, with
  a comment where the second begins. The German quotation is in roman in the original and is
  left unmarked.
- **Figure captions**: where only "Fig. N." is printed, the caption is empty; the List of
  Illustrations' descriptions (survey) were not used, since they are not printed under the
  figures.
- **Fig. 396** (PDF 782): the co-ordinate lines the text describes are scarcely visible in this
  scan; the description says so.
- **Fig. 385** (PDF 775): a library stamp (Marine Biological Laboratory) beside the figure is
  left out of the crop.
- **Stray asset**: a trial crop left `assets/ch17-figure-4022.pdf` and `.svg` (a duplicate of
  `ch17-figure-402b`); it is not used and can be deleted (I have no command to remove files).

## Conventions to add

- Small type: how to mark it (here: a comment only).
- Small-capital roman numerals in citations: lower case (here), or another form.
- A lone closing quotation mark printed without its opening one: `<rq/>`.
- Figures whose printed caption is only "Fig. N.": empty `caption`, printed number in the
  `Original` comment.
- Commas whose tails are lost in the print: read as commas (a faint mark, per the standing rule).
