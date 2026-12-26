# Notes: ch16, Chapter XVI, On form and mechanical efficiency

Printed pp. 670–718, PDF 690–738. File: `source/entries/ch16.ptx`. The chapter begins with
its heading at the top of PDF 690 and ends with "following chapter." on PDF 738, the foot
of which is blank; Chapter XVII starts on PDF 739.

## What was done

- Pass 1: read the OCR (`./scan pagetext`) of all 49 pages beside every page image;
  manifest in `manifest.md`.
- Pass 2: prose from the OCR, checked against each page image; footnotes, the small-type
  mathematics (PDF 705–706), the tables and every doubtful mark read on zooms (in `zoom/`).
  A page comment marks where each printed page begins (pages 670–718).
- 21 figures cropped (`assets/ch16-figure-1` … `-21`), each crop region checked on a zoom
  and recropped where it clipped the drawing or caught text (Figs. 331, 332, 335, 337, 338,
  339, 350, 351). Each figure has a description. None redrawn.
- Pass 3: `./scan validate` is clean, and every reference has its target.

Contents: 21 figures, 3 tables (`tabular`), 34 footnotes, no displays, no divisions. No
macros added. Display count per page: zero on every page (the mathematics on PDF 705–706 is
run into the lines of a small-type paragraph, so it is `m`).

## Structure

- No subheadings. Extra vertical space between paragraphs (PDF 693, 700, 704, 708, 710,
  715, 730, 731) is marked by comments only.
- Figures set beside or across the text are placed after the paragraph they interrupt,
  with a comment.
- Figures printed with a label only ("Fig. 331." etc.) have an empty `<caption/>` and a
  comment; those with caption text keep it as printed.
- The small-type paragraph (PDF 705–706, "Somewhat more generally…") is a plain `p` with
  the comment `<!-- Set in small type in the original -->`, as ch13 did.
- The three tables are bare `tabular`s with a comment (as ch12 did). The heading of the
  PDF 696 table, printed in italic above it, is its first row.
- Numbered cases "(1)" … "(7)" (PDF 724–728) are kept as text at the head of ordinary
  paragraphs.

## Footnotes moved or attached

- **Fig. 340's caption (PDF 716)** ends "bending-moments*." with the footnote mark in the
  caption. PreTeXt allows no `fn` in a `caption`, so the footnote ("This and the following
  diagrams are borrowed…") hangs at the end of the paragraph the figure interrupts (after
  Fidler's quotation, PDF 717), with comments at both places.
- Marks printed inside a closing quotation mark (PDF 691 "alone*.", 694 "experiment*.",
  734 "part*." and "characters†.") are attached just after the `q`, with a comment.
- Footnotes that run over a page (PDF 703→704, 711→712, 726→727, 734→735) are one `fn`
  each, with a comment where the continuation begins.

## Cross-references

- Figures in this chapter: `xref` with `text="custom"` and the printed "Fig. N".
  "Figs. 343, C and 344" (PDF 718) is two `xref`s; "Fig. 339 b", "Fig. 342, a, b" keep the
  italic panel letters after the `xref`, as `m` (like the letters "(a)", "(b)" in the
  text that follows).
- PDF 734 fn †, "Cf. *infra*, p. 727": written as printed, with
  `<!-- XREF: ch17, page 727 (PDF 747), … -->`: the paragraph on describing organisms
  "character by character" and the independent variability of parts, whose footnote †
  quotes Osborn (checked on PDF 747's OCR).
- PDF 738, "in the following chapter": `xref` to `ch17` with the printed words as custom
  text.
- Not linked (no definite place): "the Dialogue which we have already quoted more than
  once" (PDF 717), Galileo cited on PDF 697 in this chapter and elsewhere; "our former
  diagram" (PDF 714, Fig. 339).

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 700: "on which the weight of the body directly rest." ("rest" for "rests").
- PDF 711: "for Professor Fidler, in this *Treatise on Bridge-Construction*" ("this" for
  "his").
- PDF 722: "the great cantilever system is not of necessity constituted by the vertical
  column and its ligaments alone" ("vertical" where "vertebral" is meant).
- PDF 690 fn *: "anticryptic. apatetic" (a full stop where a comma is expected).
- PDF 700 fn *: "Kny, L , Einfluss" (no full stop after the initial); written "Kny, L,".
- PDF 691: "stained With heraldry more dismal" (capital W, as printed; a quotation from
  *Hamlet*).
- PDF 723 table: three rows do not add up: camel 9·25 + 4·5 = 13·75, printed gross 14·25;
  llama 1·75 + ·875 = 2·625, printed 2·75; elephant 20·5 + 14·75 = 35·25 cwts., printed
  1 ton 15·75 cwts. The percentages agree with the sums of the two parts, not with the
  gross weights. Kept, with a comment.
- PDF 700 fn: "Zugkraften", "Scheidewande" without umlauts, as printed.

## Faint or broken marks (kept at the sensible reading, with a comment)

- Commas that print like full stops (the OCR read many as full stops): PDF 692 fn †
  "moreover, Mr Abel Chapman"; PDF 697 fn "pp. 327, 328"; PDF 700 fn "Phylogenie, Flora";
  PDF 703 fn "Triepel, H.," and "Kirchner, A.,"; PDF 710 fn "p. 251, 1900". Elsewhere the
  same marks were read as commas without comment where the zoom shows a comma (PDF 694
  "muscle,", 695 "ties,", "preparations,", 714 several, 717 "diagram, or graph", etc.).
- Specks not transcribed: PDF 691 a hyphen-like mark before "fighting"; PDF 693 a comma
  after "about"; PDF 697 raised marks after "done." and "bone."; PDF 712 before "last
  thing"; PDF 715 before "hind-limbs"; PDF 717 a colon after "dimensions"; the speck
  between 40 and 20 in the PDF 696 table.
- PDF 707: "blows –or rather": a short dash after a space, written as an em dash.
- PDF 735 fn: "Gifford Lectures, p. 229" (the 2s are worn).

## Judgments a reviewer should check

- **Girder sections, PDF 696** ("an I or an ⌶"): two small bold signs, the first an I with
  equal flanges, the second an I with a narrow upper and a broad lower flange (zoom
  `p696i.png`). Written `<m>\mathbf{I}</m>` and `<m>\underline{\mathbf{I}}</m>` (a bold I
  underlined, to show the broad lower flange), with a comment. There is no character for
  the second. Please confirm the rendering in the built output.
- **Ditto marks, PDF 699 table**: printed ",," under "wire" for Brass, Iron, Steel;
  written `<rq/>` (closing double quotation mark).
- **Raised decimal point** (conventions: unsettled, flag each occurrence): the tables on
  PDF 699 (4·4, 7·6, 13·0, 15·2, 11·0, 14·5, 12·1, 1·0, 13·3, 1·35, 21·9, 1·0, 24·6, 1·2)
  and PDF 723 (14·25, 9·25, 4·5, 67·3, 32·7, 2·75, 1·75, ·875, 66·7, 33·3, 15·75, 20·5,
  14·75, 58·2, 41·8, 8·25, 4·75, 3·5, 57·6, 42·4, 15·5, 8·5, 7·0, 54·8, 45·2): written
  with · (U+00B7), as ch12 and ch14 did. No raised points in the prose or the formulae.
- **Product full stop**, PDF 705: "CD = q . area of CD", "= q . a/cos θ": `q\,.\,` after
  the convention's `k\,.\,L^{2}`.
- **a / α** (conventions: unsettled, flag each occurrence): PDF 705–706, the
  cross-section "a" in "cross-section a", "P = pa", "pa cos θ", "pa sin θ", "q . a/cos θ",
  "qa/cos θ": the italic a with a straight stem, at footnote-type size; the meaning (an
  area, multiplied by a stress) also gives a. Written `a`. PDF 713: "AaB", "a" and the
  italic panel letters a, b of Figs. 339 and 342 (PDF 713, 717): written `a`.
- **θ**: PDF 705–706 and the label of Fig. 338: the closed theta, `\theta`.
- Fig. 334's caption prints "Schäfer, from"; the OCR's "Schafer." is wrong.
- Fig. 343 is printed with its label above Fig. 344, and Fig. 344's label has no full stop
  ("Fig. 344"); noted in a comment.
- Footnote titles: italic titles of books and journals are `pubtitle`; titles of papers
  printed in roman are plain; italic Latin words (*int. al.*, *ibid.*, *seq.*, *ibi cit.*,
  *infra*) are `em`. Gilmore's "(*Restoration of Stegosaurus*)" (PDF 727), printed in
  italic, is a `pubtitle`.
- Small-capital volume numerals in citations are written in lower case (lxviii, vii,
  xxxii, l, li, xxii, viii, i, clxxx, iii, xx, xiv, lxxviii, xxxiv, xlvii, lxxii, xxiv,
  xliv, lix, lx, lxviii, xxvi, lxix, xlii, i), following ch1, ch10, ch12, ch13, ch14. The
  italic capital "Bd. I" (PDF 703, inside an italic title) and "I. Ostéologie" stay
  capital. Abel's "v. 1909–10" (PDF 726) is printed as a lower-case "v."
- Nested quotations: single quotes inside double are `sq` (PDF 692 fn † 'vanishment',
  PDF 734 fn ‡ 'Entelechy'); where the page prints double quotes inside a double-quoted
  passage (PDF 692, "explain"), nested `q`.
- Italic generic names follow the page: italic in the table (PDF 699) and "Diplodocus
  Carnegii" (PDF 722), *Procetus* (PDF 736 fn); roman where printed roman (Iguanodon,
  Diplodocus, Stegosaurus, Titanotherium in the text and captions).

### Hyphens at line ends

- Kept (compounds the entry prints hyphenated mid-line, or compounds of the book's habit):
  wasp-like (691), rich-coloured (692 fn), suspension-bridge (694), compression-strains
  (695), mirror-image (698), wheat-straw (697), blood-vessels (701), compression-member and
  tension-member (703, 713, 719, 731; printed hyphenated mid-line elsewhere), bending-moments
  (716, 717), hind-limbs (726), high-arched (728), chevron-bones (729), Fuss-skelets (703
  fn, German; kept with its hyphen as the line-end split of a triple s, a judgment).
- Joined: anticryptic (690 fn; "procryptic" in the same line is one word), demonstration,
  investigation, wonderment, constrained, reasonably, condition, compression, construction,
  misleading, approximately, Knochenformen (697 fn), strengthened, Zugkraften (700 fn),
  longitudinal, regularity, orthogonally, menschlichen, Wirbelthierknochens (703 fn),
  horizontally, encouragement, understood, comprehensive, disposition, arrangement,
  Comparative (Fidler's heading, 711), compressions (712 fn), Furthermore, admirably,
  constituted (714, 715), Nevertheless, Culmann (717), circumstances, quadrupedal (718),
  transferred, vertebral, corresponds, ligaments, proportional, distribution, correspondingly,
  exceptionally, cantilever, represents, continuous, transverse, indispensable,
  interspinous, construction (731), harmoniously, developing, characters, circumscribe,
  intermediate, environment, transformation, constitute (722), remember.

## Renumbered divisions

None.

## Conventions to add

- **Girder-section signs** (PDF 696): `\mathbf{I}` for the I-section, `\underline{\mathbf{I}}`
  for the section with the broad lower flange (until a reviewer decides otherwise).
- **Ditto marks** in tables (",,"): `<rq/>`.
- **Footnote mark in a caption**: the footnote hangs at the end of the paragraph the
  figure interrupts, with comments at both places.
- Small-capital volume numerals in lower case (already the practice of five entries; not
  yet in `conventions.md`).

## Commands

Besides the `./scan` commands, a few read-only `cat`, `grep` and `sed` commands were run
early on to read `job.yml`, the conventions, the skill's references, `survey.yml` and
earlier entries for their conventions; nothing was written by them.
