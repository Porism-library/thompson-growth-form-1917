# Notes: ch13, Chapter XIII, The shapes of horns, and of teeth or tusks: with a note on torsion

Printed pages 612–634, PDF 632–654. The chapter fills its pages alone: it begins at its own
heading at the top of PDF 632 and ends at the foot of PDF 654 (Chapter XIV starts on PDF 655).

## What was done

- Pass 1: read every page image beside `./scan pagetext 632 654`; manifest in
  `transcription/entries/ch13/manifest.md` (divisions, figures, footnotes, ids).
- Pass 2: wrote `source/entries/ch13.ptx`. Prose from the OCR, checked line by line against the
  page images; every italic word, footnote and caption read on a zoom. Line-end hyphens joined
  ("investigation", "symmetry", "unnecessary", "everywhere", "plasticine", "hedgehog",
  "logarithmic", "fundamental", "inaccuracies", "anticlastic"); "longer-horned" (PDF 632) keeps its
  hyphen, as a compound like "long-horned" (printed mid-line on PDF 637).
  Seven figures cropped by hand (`assets/ch13-figure-1` … `-7`), with the printed captions and a
  description each. 13 footnotes, each with its `Original` comment. A page comment at the start
  of each of the 23 printed pages.
- Pass 3: `./scan validate`: clean; every reference has its target.
- No macros added to `main.ptx`. No displayed mathematics in the chapter (0 displays on every
  page); inline only: θ (PDF 637) and the ratio 9 : 8 : 5 (PDF 638, twice).

## Structure (judgments for the reviewer)

- The three centred italic headings with no number (*A further Note upon Torsion.* PDF 644,
  *Of Deer's Antlers.* PDF 648, *Of Teeth, and of Beak and Claw.* PDF 652) are `section`s, so
  the text before the first one is an `introduction`. PreTeXt numbers them 13.1, 13.2, 13.3; the
  original prints no number. Nothing in the book refers to them by number.
- Two breaks marked only by extra space (PDF 638 after "blunter cone."; PDF 647 after "latter."):
  a comment only.
- One paragraph set in small type (PDF 639, "For these two opposite directions of twist Dr
  Wherry…"): a plain `p` preceded by the comment `<!-- Set in small type in the original (PDF 639). -->`.
- Figs. 321 and 322 (PDF 643), set side by side and printed with their numbers only and no
  caption text: a `sidebyside` of two `figure`s, each with an empty `caption`. They are placed
  after the paragraph that ends on p. 624, which is where the paragraph they interrupt ends.
- Fig. 318 (PDF 635): the library stamp overlaps the right-hand horn tip; the crop stops at
  the tip, so a sliver of the stamp's edge remains. The description says so.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| *A further Note upon Torsion* (no number) | 13.1 | `ch13-section-torsion` |
| *Of Deer's Antlers* (no number) | 13.2 | `ch13-section-antlers` |
| *Of Teeth, and of Beak and Claw* (no number) | 13.3 | `ch13-section-teeth` |

## References

- "(on p. 555)" (PDF 637): `<!-- XREF: ch11, page 555 (PDF 575), the angle θ … -->`; ch11 not
  yet transcribed.
- "referred to on p. 560" (PDF 639): `<!-- XREF: ch11, page 560 (PDF 580), the opposite spirals of the apple-snail -->`.
- "(p. 618)" (PDF 641): `xref` to the paragraph `ch13-p-cardboard` (the cardboard-triangle experiment).
- "the paper quoted on p. 614" (footnote, PDF 644): `xref` to footnote `ch13-fn-brooke-sheep`.
- "Fig. 321", "Fig. 322" in the text: `xref`s to the figures, text custom.
- Not linked: "in a preceding chapter" (PDF 635, no page given), "the last page" (PDF 653, words,
  not a page number), "op. cit. p. 892" (Brooke's paper, outside the book).

## Looks wrong in the original (kept as printed)

- PDF 634, footnote †: "*P.Z.S.*, p. 511. 1875." — a full stop after 511 where the book's other
  references have a comma; confirmed at 600 dpi.

## Faint marks read at their sensible reading (no question for a person)

- PDF 637: "moufflon, *Ovis Ammon*, etc." — the mark after "moufflon" looks like a round dot at
  600 dpi; read as a comma of the list (comment in the source). Several commas on these pages look
  like full stops at 150 dpi and show their tails at 600 dpi ("diameter, for" PDF 639; "visible,"
  PDF 653; "longer, the" PDF 653); the OCR's full stops there are its own.
- PDF 647: "seen how one effect": a speck after "how", above the baseline, not transcribed (comment).
- PDF 636 "have·no", PDF 654 "twist̊ed", PDF 648 "But' let": specks, not transcribed.

## Spellings checked on the image

- "moufflon" (PDF 637), "Scinde", "sambur", "scolloped", "unmistakeable", "florence flask",
  "shew"/"show" both occur (kept as printed in each place: "enough to show" PDF 635, "shews"
  elsewhere), "Lönnberg" with umlaut in every footnote and caption, "Abhängigkeit",
  "Blutgefässe", "Permeabilität", "Tröndle", "Rörig", "considérations", "Étrangers",
  "révolutifs spontanés".
- Taxon names in roman where the page sets them roman (Ceratorhinus, Oryx, Dentalium, Machairodus,
  Geomys, Babirussa, Coassus, Cariacus, Cervidae, Nautilus); italic where italic (*Ovis Ammon*,
  *Ovis Poli*, *O. hodgsoni*, *Capra falconeri*, *Capra sinaitica*, *Solanum Dulcamara*,
  *Cervus Duvauceli*, *Mastodon angustidens*, *M. arvernensis*).

## Conventions to add

- **Small type** (a paragraph set in smaller type in the body): a plain `p` with the comment
  `<!-- Set in small type in the original (PDF N). -->`. No earlier entry had to choose.
- **Degrees** in prose: `<degree/>` (validation warns on the Unicode °).
- **Unnumbered centred headings inside a chapter**: `section`s (PreTeXt numbers them), with the
  text before the first in an `introduction`.
- Followed from ch1/ch10 (not yet in `conventions.md`): small-capital volume numerals in lower
  case (xiv, xxvi A, xlviii, x, xi, ii); article titles in footnotes left plain, journal and book
  titles `pubtitle`; a footnote mark printed inside a closing quotation mark is moved after the
  `q` (a `fn` is not allowed inside `q`), with a comment.
