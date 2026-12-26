# Notes: ch14, Chapter XIV, On leaf-arrangement, or phyllotaxis

Printed pp. 635–651, PDF 655–671. File: `source/entries/ch14.ptx`. The chapter begins with
its heading at the top of PDF 655 and ends with "idealism." on PDF 671; Chapter XV starts on
PDF 672.

## What was done

- Pass 1: read the OCR (`./scan pagetext 655 671`) beside every page image; manifest in
  `manifest.md`.
- Pass 2: prose from the OCR, checked against the page images; footnotes, every formula and
  doubtful marks read on zooms (in `zoom/`; 600 dpi for the continued fraction on PDF 663).
  A page comment marks where each printed page begins.
- Three figures cropped (`assets/ch14-figure-1` … `-3`), each looked at after cropping
  (Fig. 326 cropped a second time, shorter, because the first crop caught the top of its
  label). Each has a description. None was redrawn.
- Pass 3: `./scan validate` is clean, and every reference has its target. (The first run
  refused a `fn` inside a `q`; see below.)

Contents: 35 paragraphs of text (plus 4 in the figure descriptions), 13 footnotes, 3 figures, no displays, no divisions, no tables. No
macros added.

## Structure

- No subheadings. The four wider gaps between paragraphs (PDF 658, 659, 661, 667) are
  marked by comments only.
- Figs. 325 (set at the left of the text, PDF 664), 326 and 327 (set across the page in the
  middle of a paragraph, PDF 665, 668) are placed after the paragraph they interrupt, with a
  comment.
- The figures are printed with only their labels ("Fig. 325." etc.), with no caption text.
  Each `figure` has an empty `<caption/>` and a comment saying so. (The survey's figure list
  gives the List of Illustrations' short descriptions, e.g. "Diagram of spiral phyllotaxis
  (P. G. Tait)". These are not printed under the figures, so they are not used.)
- Display count: none on any page. The continued fraction on PDF 663 is in the line of a
  footnote, so it is an `m`.

## Cross-references (written as printed, with XREF comments; the target entries are
## not transcribed yet)

- PDF 663 fn †, "cf. supra, p. 480": ch9, p. 480 (PDF 500), the footnote quoting Kepler's
  *De nive sexangula* on the dodecahedron and icosahedron.
- PDF 670, "spoken on p. 511": ch11, p. 511 (PDF 531), the isosceles triangle with an angle of
  36° and its gnomon (Fig. 254).
- PDF 660 fn †, "in the eighth chapter of the present book": `xref` to `ch8`, with the
  printed words as custom text.
- Not linked (no definite target): "in a previous chapter" (PDF 659, presumably ch11) and
  "Naber's book, already quoted" (PDF 670; quoted in ch11's footnotes, e.g. PDF 531).
- References to Figs. 325–327 are `xref`s with `text="custom"` and the printed "Fig. N".

## Judgments a reviewer should check

- **Continued fraction, PDF 663 fn †.** The page prints "1 + 1/(1+) etc." (the second 1 over
  a bar, "1+" under it) and also one more "1" set above the first "1", with a small dot
  between them. That upper "1" has no fraction bar and fits no reading of the formula I can
  confirm. Written `1 + \cfrac{1}{1+}` etc., leaving out the upper "1", with a comment. A
  person should decide whether that "1" is part of the formula (zoom
  `zoom/p663cf3.png`).
- **a / α (conventions: unsettled, flag each occurrence).** The italic lower-case *a* of
  Tait's diagrams, PDF 664–666 ("A, a", "from a", "aO", "Aa", "(or a)", "than to a", "aS",
  "aT", "a, 3, 6"), has the straight right stem of the single-storey italic a. It is also
  the label "a" in Figs. 325, 326, set against "A". Written `a` throughout.
- **Raised decimal point (conventions: unsettled, flag each occurrence).** PDF 669
  "0·61803..." and PDF 670 "·625", both in prose. Written with · (U+00B7), as ch12 did.
- **Product full stop.** "F(φ . sin θ)" (PDF 657, 671): `F(\phi\,.\,\sin\theta)`, after the
  convention's `k\,.\,L^{2}`.
- **φ**: the closed phi with a vertical stroke, `\phi` (PDF 657, 671).
- **Minus printed as a dash.** PDF 665 "m—n": written `m-n`, with a comment (the plain
  reading, by the rule of clarity). PDF 666 prints ordinary minus signs "(13 − 8)", "(8 − 5)".
- **"Fig. 327, a—d"** (PDF 667): a long dash between italic a and d; written `<em>a</em><ndash/><em>d</em>`
  as a range.
- **Footnote inside a quotation, PDF 667.** The mark * stands after "13, etc." inside Tait's
  quotation. PreTeXt allows no `fn` in `q`, so the footnote is attached after the closing
  quotation mark ("etc., etc."), with a comment where the mark is printed.
- Hyphens kept: "semi-ellipsoidal" (PDF 659, hyphen after "semi" is mid-line),
  "right-handed"/"left-handed" (printed so mid-line, PDF 663), "cone-scales" (printed so
  mid-line, PDF 662), "ground-plan" (PDF 667, split at the hyphen; not printed elsewhere in
  the entry, kept as a compound). Joined: arrangement, discussion, sunflower (twice),
  denominator, construction, connecting, completely, comparative, successional,
  architecture, accommodable, comparatively, Fibonacci (printed whole in the PDF 663
  footnote), convention.
- Small-capital volume numerals are written in lower case (xv, xviii, vii, viii, xii,
  lviii, xxi, i, lxviii, xxvi, ix), as ch12 did.
- Italic titles of books and journals in the footnotes are `pubtitle` (including *Curves of
  Life* in the text, PDF 659, and *De nive sexangula*, PDF 663). Paper titles printed in
  roman are plain. "ibid.", "op. cit.", "supra", "n.d." and *Sectio aurea* are `em`.
- Names printed in roman are kept roman: Naturphilosophie (PDF 655), Pteris (PDF 660 fn).
  "sectio aurea" is italic on PDF 669 (`em`) but roman inside quotation marks on PDF 670.

## Faint or broken marks kept at their sensible reading

- PDF 661: "by no means "subjective"  The designer": no full stop is printed after the
  closing quotation mark (zoom). Kept without one, with a comment (see below).
- PDF 665: "from a, such": the comma is faint (OCR "a."). Read as a comma.
- PDF 670 fn *: "Deutsche Vierteljahrsschrift, p. 261": the comma prints as a low dot. Written
  as a comma, with a comment.
- PDF 671: "years ago, all such": the comma is faint. Read as a comma.
- Specks left out: PDF 660 ("infrequent .one", "either'"), PDF 669 ("dealing,.such", a speck
  under "Great Pyramid"), PDF 671 ("matters, which", a low speck after "matters", not a
  comma), PDF 658 (a dot after "decussate.", a mark before "The first").
- PDF 657: the c of "precisely" is broken (OCR "pretisely"); PDF 657 "fractional" has a
  blot on the o.

## OCR errors corrected (the page is right)

"wpon"→"upon", "asd"→"as φ", "4"→"A" (several), "¢"→"φ", "8"/"@"→"θ", "F(¢.sin@)"→
"F(φ . sin θ)", "C’"→"C", "4d"→"A", "EF"→"E", "dA, B, CU"→"A, B, C", "deseribed"→
"described", "hke"→"like", "sav"→"say", "LHAF"→(running head), "hnes"→"lines", "themy"→
"them†", "ease"→"case", "claborate"→"elaborate", "conneeted"→"connected", "T have"→
"I have", "p. £2"→"p. 42", "familar"→"familiar", "dise"→"disc", "qurca"→"aurea", "tiber"/
"itber"/"iiber"→"über", "Lxvimt"→"lxviii", "connerion"→"connexion", "1s"→"is", "»"→"n",
"J"→"l", "da"→"Aa", "«"→"a", "Tf"→"If", "m == 18"→"m = 13", "<pso"→"ipso", "im more"→
"in more", "Jet"→"let", "cone to"→"come to", "¢"→"t", "1= 2"→"t = 2", "spival"→"spiral",
"poits"→"points", "atthe"→"at the", "(JY)"/"A."→"(K)"/"K.", "ot"→"of", "angie"→"angle",
"fé"→"φ", "altermg"→"altering", "0!"→"of", "ayo"→"ago", "mystica!"→"mystical", "Ja"→"la",
"Set."→"Sci.", "vil"/"vim"/"xu"/"tv"/"Xxt"/"xvin"→"vii"/"viii"/"xii"/"lviii"/"xxi"/
"xviii", "rectis¢riées"→"rectisériées", "Normalverhdliniss"→"Normalverhältniss",
"Phyllotarie"/"Phyllotaris"→"Phyllotaxie"/"Phyllotaxis", "Jlechanische"→"Mechanische",
"Genve"→"Genève", "1389"→"139", "Vortrige"→"Vorträge", "Méglichkeit"→"Möglichkeit",
"Verstiindnisses"→"Verständnisses", "Gewdchse"→"Gewächse", "ete."→"etc.".

## Looks wrong in the original (kept as printed; each confirmed on a zoom)

- PDF 656 fn *: "Sach's Botany" (for Sachs's). Kept, with a comment.
- PDF 656 fn *: "Sur la disposition symmétrique" (French has "symétrique"). Kept.
- PDF 661: no full stop after "subjective" before "The designer". Kept, with a comment.
- PDF 663: Beal's percentages "92 … 6 … 4 per cent." add up to 102. Kept (the author's
  figures; not marked in the file).

## Renumbered divisions

None.

## Conventions to add

- A footnote whose mark is printed inside a quotation goes right after the closing `q`, with
  a comment where the mark stands (ch12 did the same).
- A figure printed with its label only gets an empty `<caption/>` and a comment; the List of
  Illustrations' descriptions are not used as captions.
- A minus printed as a long dash inside a formula ("m—n") is written as an ordinary minus,
  with a comment.
