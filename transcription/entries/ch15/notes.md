# Notes: ch15, Chapter XV, On the shapes of eggs, and of certain other hollow structures

Printed pages 652–669, PDF 672–689. The chapter fills its pages alone: its heading is at the
top of PDF 672, and Chapter XVI begins on PDF 690.

## What was done

- Pass 1: looked at every page image beside `./scan pagetext 672 689`; manifest in
  `transcription/entries/ch15/manifest.md` (divisions, figures, footnotes, ids).
- Pass 2: wrote `source/entries/ch15.ptx`. Prose from the OCR, checked against the page images;
  every footnote, caption, italic word and formula read on a zoom (300–600 dpi). A page comment
  at the start of each of the 18 printed pages. 21 footnotes, each with its `Original` comment.
  Three figures cropped from the scan (`assets/ch15-figure-1` … `-3`), not redrawn.
- Pass 3: `./scan validate`: clean; every reference has its target.
- No macros added to `main.ptx`.
- Displays: one in the whole chapter (PDF 685, `P = p_n + T(1/r + 1/r').`), one `md` in the
  file; every other page has none. All other mathematics is inline in the original and in the file.
- Line-end hyphens joined: mathematical (×2), naturalists, peristaltic, accordingly,
  development, inextensible, everywhere, approximately, irregularities, illustrated, compared,
  conclusions, phenomenon, considerably, intercostal, hydrodynamical. Kept: "lateral-spined"
  (PDF 680 footnote; a compound, "terminal and lateral-spined"), "co-ordinates" (PDF 682,
  hyphenated mid-line).

## Structure (judgments for the reviewer)

- The two centred italic headings with no number (*On the Form of Sea-urchins*, PDF 681; *On the
  Form and Branching of Blood-vessels*, PDF 685) are `section`s, so the eggs text before the first
  is an `introduction` (the convention ch13 used).
- Breaks marked only by extra space (PDF 676, 680, 686 twice): a comment only.
- The numbered points (1)–(5) on PDF 674–676 are paragraphs, each beginning "(1)" etc., as
  printed; not an `ol`.
- Fig. 328 interrupts a paragraph (pp. 663–665); it is placed after that paragraph. Figs. 329 and
  330 are set beside the text; each is placed after the paragraph it stands beside. Both print
  only their number, so their `caption` is empty (the survey's captions come from the List of
  Illustrations, not the page).
- Two footnote marks stand inside quotations: ‖ after "Nature had foreseen" (PDF 673) and † after
  "[? sizes]" (PDF 689). A `fn` may not stand inside `q`, so each is moved just after the closing
  quotation mark, with a comment. The second is the bigger move: the mark comes a few words before
  the end of the quotation.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| *On the Form of Sea-urchins* (no number) | 15.1 | `ch15-section-sea-urchins` |
| *On the Form and Branching of Blood-vessels* (no number) | 15.2 | `ch15-section-blood-vessels` |

Nothing in the book refers to them by number.

## References

- "(Fig. 328)", "in Fig. 328" (PDF 683, 684), "in Fig. 330" (PDF 688): `xref`s, custom text.
- "the orthotoluidene spoken of on p. 219" (PDF 683): `<!-- XREF: ch5, page 219 (PDF 239), Mr
  Darling's drops of orthotoluidene in water -->`. ch5 is not yet transcribed.
- Not linked: "the forms of cells" (PDF 678, no page given).

## Looks wrong in the original (kept as printed)

- PDF 684, Fig. 328 caption: "H. Asthenosoma", a full stop where the other labels have commas
  (600 dpi).
- PDF 688: "let us call the angles *PCD*, *PCE*, x₁, x₂": *PCE* where the next angle in the figure
  would be *PDE*. Confirmed at 600 dpi.
- PDF 689, footnote *: "Volkmann, E H. Weber": no full stop after E (600 dpi).
- PDF 688, Fig. 330: the lowest angle is lettered x with no subscript 1 visible (the text calls it
  x₁). Left in the crop as drawn; the description says so.

## Faint or broken marks read at their sensible reading (no question for a person)

- PDF 672: "mathematical· sense": a speck after "matical", not a full stop; not transcribed.
- PDF 673, footnote §: "moyen" prints without the tail of its y and reads "moven" at 600 dpi;
  the y of "Lafresnaye" above has its tail. Transcribed "moyen", with a comment. (If a reviewer
  reads it as a true misprint, it becomes "moven".)
- PDF 673, footnote †: "Vögel": the umlaut prints as a short bar over the o; written ö (comment).
  In footnote ¶ and PDF 674 ‡ it is a plain umlaut.
- PDF 674, footnote ‡: "Raymond Pearl, Morphogenetic": the comma is faint; kept.
- PDF 676, footnote *: "Ellis's note": the second l is broken and looks like a t ("Eltis's" at
  600 dpi); transcribed "Ellis's" (R. L. Ellis, Bacon's editor), with a comment.
- PDF 682: a blot before "But there is this important difference": not a footnote mark (the page
  has no footnote); not transcribed.
- PDF 683, footnote: "*Theoretical Forms of Drops, etc.*": a comma after Drops (its tail shows at
  600 dpi), not the OCR's full stop.
- PDF 689, footnote *: "Arteries, *Phil. Trans.*": a comma (600 dpi).

## Typography and glyphs

- Point letters in the blood-vessel pages (*AB*, *ACP*, *CD′*, *DE′E*, …) are italic capitals on
  the page and are written as mathematics (`<m>AB</m>`); the labels in the figures are upright sans.
- The angles are x₁, x₂, x₃ (italic x), not Greek χ: the same x as in the figure labels.
- "1 : 6·8" (PDF 686, footnote †): raised decimal point written `6{\cdot}8` as `conventions.md`
  says, a convention not yet settled there. Flagged for the reviewer.
- Degrees "70° to 90°" (PDF 688): `<degree/>` (ch13's convention).
- The ellipsis "où...il" (PDF 673, footnote ‖, three close dots): `<ellipsis/>`.
- Small-capital volume numerals in lower case (v, liii, vi, xxvi, xii, xiii, xvi, i, ii), as in
  ch1, ch10 and ch13.
- Taxon names kept roman or italic as printed: italic *Bilharzia* (*Schistosoma*) *haematobium*,
  *S. Mansoni*, *S. japonicum* (PDF 681), *Echinus acutus*, *Phormosoma luculenter*, *P. tenuis*
  (caption); roman Bilharzia (PDF 681 second paragraph, PDF 680 footnote), Palaeechinus, Echinus,
  Phormosoma, Asthenosoma, Urechinus, Coelopleurus, Cidaris, Genicopatagus.
- Book and journal titles in footnotes are `pubtitle`; article titles plain; *ibid.*, *cit.*,
  *etc.* (Hales quotation) and *Introduction* (Hales) are `em`, as printed in italic.

## Conventions to add

- None new. Followed from ch13: unnumbered centred headings as `section`s, `<degree/>`,
  lower-case small-capital numerals, a footnote mark inside a quotation moved after the `q`.
- Suggested: `<ellipsis/>` for an ellipsis printed as three close dots in prose.
