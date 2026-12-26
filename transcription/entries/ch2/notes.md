# Notes: ch2, Chapter II, On magnitude

Printed pp. 16-49, PDF 36-69. File: `source/entries/ch2.ptx`.

## What was done

- Pass 1: read the OCR text (`./scan pagetext 36 69`) and every page image; manifest in
  `manifest.md`.
- Pass 2: transcribed the whole chapter, from the heading "CHAPTER II / ON MAGNITUDE"
  (PDF 36) to "differences of degree." (PDF 69; the rest of that page is blank, and
  Chapter III begins on PDF 70). Prose from the OCR checked against the page images;
  every display, inline formula, footnote with numbers or foreign words, and every doubtful
  punctuation mark read on zooms (in `zoom/`). A page comment marks where each printed
  page begins (34), and a comment marks where each of the four run-on footnotes continues.
- Figures 1 and 2 cropped (`assets/ch2-figure-1`, `assets/ch2-figure-2`) and checked by
  reading the crops.
- Pass 3: `./scan validate` is clean; every reference has its target.

Contents: 73 paragraphs, 55 footnotes, 14 displays (all unnumbered; per page: PDF 36: 1,
42: 1, 45: 1, 46: 1, 60: 4, 61: 6, which agrees with the page images), 2 figures, no
tables, no divisions. No macros added.

## Structure

- No headings inside the chapter; running-head topics left out (see manifest).
- Displays with a word set to their left ("or", "and", "Therefore", "But", "But, again,")
  are `md` with one `mrow` per printed line, the word as `\text{...}` before the alignment
  point. In the PDF 45 display the words "and" and "or" stand in the formula column on the
  page, so they are placed after the alignment point; the two continuation lines
  ("= l² × √l × l", "= l^{3½}") are lined up with `\phantom{W = mV^2}`.
- Fig. 1 (PDF 57) is placed after the paragraph that runs from p. 37 onto p. 38; Fig. 2
  (PDF 59) between the two paragraphs it separates on the page.

## Footnotes inside quotations

PreTeXt allows no `fn` inside `q`. Four marks are printed inside the closing quotation
mark: "possint*." (PDF 48), "world‡." (PDF 48), "Atom*," (PDF 60), "heat*." (PDF 65). In
each the `fn` follows `</q>`, with a comment giving the page's order.

## Cross-references

- PDF 40: "when we come to treat of 'form and mechanical efficiency'": the quoted words are
  the link text of an `xref` to `ch16` (On form and mechanical efficiency). **Reviewer:**
  keep or drop this link.
- PDF 56: "In Fig. 1" is an `xref` (text "Fig. 1") to `ch2-figure-nerve-cells`. Fig. 2 is
  referred to only as "the preceding diagram" (PDF 59), left as words.
- PDF 37 "when we come to consider more particularly the rate of growth" and PDF 54 "in our
  discussion of the rate of growth" (both pointing at Chapter III) are left as plain words:
  they are not references in the book's form.
- PDF 61: "therefore (from equation (5))". No display in the chapter is numbered. Counting
  the displays of Errera's calculation from "(M) = 8·6 × M × 10⁻²²" (PDF 60), the fifth is
  "18 × 10⁻⁴ × 10⁻⁹ = 18 × 10⁻¹³ mgm." (PDF 61), the weight of the micrococcus, which is the
  quantity the next display multiplies by 14/100. That display has the id
  `ch2-eq-micrococcus-weight` and a comment; "(5)" is left as printed text with a comment
  ("probably"), not made a link. **Reviewer:** decide whether to link it.

## Renumbered divisions

None.

## Conventions followed, and occurrences to flag

- ∝ as `\propto` (PDF 36). μ as `\mu`, always inside `<m>` with a thin space (`{\cdot}15\,\mu`).
- **Raised decimal point (unsettled in conventions; flagged as asked).** As in ch12 and
  ch15: `{\cdot}` inside mathematics, the character · (U+00B7) in prose. Occurrences:
  PDF 45 (11·3, 1·4), 46 (1·414 twice), 51 (14·7 twice), 58 (·34 μ, ·00034, ·00025,
  ·00015, ·15 μ, 1·5), 59 (Fig. 2 caption: 7·5, 0·5, 0·15), 60 (1·75 twice, 8·6 three
  times, 0·15 twice), 61 (8·6, 8·7 twice, 2·5 twice, 2·9), 63 (0·05, ·006, ·002, ·001,
  ·1, ·05), 65 (2·5, ·25), 68 (·00016, ·16 μ three times).
- **Product full stop (unsettled).** `k\,.\,L^2` as conventions write it: PDF 36 (twice),
  37 (W = k . L³), 43 footnote (S . V², R . V).
- Degrees on PDF 66 (100°, 14°) are `<degree/>`, as validation asks.

## Conventions to add

- Ratio sign "::" (PDF 46, "W : w :: L³ : l³ :: 8 : 1") written `\mathrel{::}`.
- A range printed with a dash inside a formula (Fig. 2 caption, "4 — 15 μ × 1 μ",
  "0·5 — 1 μ") written with an en dash, `\text{–}`, so it is not read as subtraction.
- Mixed fractions as powers: `2\tfrac{1}{2}`, `l^{3\frac{1}{2}}`, `2^{3\frac{1}{2}}`.
- A "fraction" of words (PDF 51, amplitude over time) written `\dfrac{\text{amplitude}}{\text{time}}`.
- Measures with μ in prose are `<m>` (`<m>{\cdot}16\,\mu</m>`), while plain decimals in
  prose keep the character · ("·00016 mm.").

## Judgments a reviewer should check

- Square roots, all printed short over a single letter or digit: √l (PDF 42, 45, 46), √2
  (PDF 46), √a/√b and √a : √b (PDF 51). Each covers the one symbol after it.
- Punctuation read through damage, kept at the sensible reading with a comment:
  "used,—we" (PDF 51, the page shows "used, -"); "carry it,—like" (PDF 69, the page shows
  "it. -like"). Commas that print like dots in this face read as commas: "growth, whose",
  "produced, by" (PDF 54), "implies, we", "physiologically, and" (PDF 62), "Lights, which"
  (PDF 68), "representation, rei simulacrum et imago, of" and "infusoria, is" (PDF 67).
- Specks not transcribed (comments in the file): before "Trans. Zool. Soc." (PDF 40 fn ‡),
  after "lung-space" (PDF 43), after "pp" (PDF 48 fn †), over "matematiche" (PDF 39 fn *),
  over "A very familiar case" (PDF 64; it is not a quotation mark).
- Broken letters, transcribed as the word: "about" (PDF 55, u broken), "corpuscles" (PDF 56
  fn †, r broken). OCR errors corrected from the image: "Errera" (OCR "Krrera"), "Eiffel"
  ("Hiffel"), "Es ist" ("Ks ist"), "linear" ("lineav"), "or at least" ("cr"), "di Embryolog."
  ("dt"), "Erkenntniss" ("Erkenniniss"), "p. 243" ("248"), "Rayleigh" ("Ravleigh").
- Line-end hyphens. Joined: phenomenon, phenomena, therefore, individuals, proportional,
  importance, determination, complementary, produced, meanwhile, protoplasmic,
  heterogeneities, distribution, linear dimensions, micrococcus, concordant, formidable,
  structureless, pathogenic, contributed, example, atmosphere, quadrupeds, consequences,
  impossibile (Latin, PDF 48), Wirkungssphäre (German, PDF 55 fn), Zellenzahl (PDF 58 fn),
  "square roots" (PDF 51; the entry prints "square roots" open on the same page),
  "interrelation" (PDF 62; split "inter-/relation", no other instance; the entry prints
  "intermolecular" closed). Kept with the hyphen, as compounds of two words in a book that
  hyphenates such compounds throughout (each split at its own hyphen, no other instance
  in the entry unless named): measuring-rod (PDF 37), flag-staff (PDF 40), limb-bones (PDF 41),
  cross-section (PDF 41; printed with a hyphen mid-line on PDF 38), steam-engines (PDF 43),
  long-distance (PDF 44), wing-area (PDF 44; also mid-line), bath-towel (PDF 52), rain-drop
  (PDF 53), surface-energy and surface-tension (PDF 54, 63; both also mid-line),
  foot-and-mouth (PDF 59), Blood-corpuscles (PDF 56 fn; blood-corpuscle mid-line elsewhere).
  **Reviewer:** flag-staff, rain-drop and bath-towel are the doubtful ones.
- "surface tension" is printed both open (PDF 53, "action of surface tension on") and
  hyphenated mid-line; each kept as printed.
- Roman volume numbers in small capitals written in lower case (iii, vii, viii, iv, xxx,
  ii, i, xix, xxi, xxix, xx, xxii, xvii, xix, xxv–xxviii, xii, lxvii, vi, xxx, v, xviii,
  x, xi, xlviii, cliii, mdcxxxviii). "De Motu Animalium, I, prop. cciv" (PDF 48) has a
  full capital I, kept.
- Italic in the text: `em` for emphasis and foreign phrases (attention, scale, proportion,
  bending moments, dugento braccia alta, equal strength, correspondence of speeds, surface,
  length, heating-surface, square, steamship comparison, must, minimum, necessary speed,
  à fortiori, relatively to the air, starts, the stressed clauses on PDF 44-45,
  pendulum-rate, angle, arc, amplitude, facilitated, outer, order, sum, possible, maximal,
  nil, ad infinitum, particulam undique desectam, facile princeps botanicorum, business,
  rei simulacrum et imago, in vacuo, may, mare liberum, kinds, form, is, int. al., ibid.,
  op. cit.); generic names (Crepidula, Micromonas mesnili, M. progrediens, Micrococcus
  progrediens, Spirochaete pallida, Bacillus anthracis). "Rana" (PDF 56 fn) and
  "Spirillum" (PDF 66) are roman on the page and kept roman. "Growth and Form" (PDF 54),
  the book's own title, is `pubtitle`. Titles of papers, printed in roman, are plain text.
- The Boveri title (PDF 58 fn) is italic on the page from "Zellen-studien" to
  "Ausgangszellen." and is one `pubtitle`, its final full stop inside.
- Ellipses and dashes: none of the former; the em dashes are `<mdash/>`; page and year
  ranges `<ndash/>`.
- Apostrophes typed as ASCII ', including "'Varsity" (PDF 44).
- Percent printed with a space ("85 %", PDF 60, 61), kept.

## Looks wrong in the original (kept as printed)

- PDF 39 fn ‡: "Properties of Matter, 1907, p 99." – no full stop after "p" (comment).
- PDF 43 fn *: "= H/V = V⁶, That is to say" – a comma before a capital, clearly printed
  as a comma on a 600-dpi zoom (comment).
- PDF 60 fn †: "Bull. Soc. R. des Sc méd. et nat." – no full stop after "Sc" (comment).
- PDF 60, display: "π/6 × 0·15³ μ, = 18 × 10⁻⁴ cubic microns;" – the comma before "=" is
  printed; kept.
- PDF 61: "from equation (5)" – no display is numbered (see Cross-references).

## Nothing unreadable.
