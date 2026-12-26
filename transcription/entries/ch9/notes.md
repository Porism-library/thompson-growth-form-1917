# Notes: ch9, Chapter IX, On concretions, spicules, and spicular skeletons

Printed pp. 411–487, PDF 431–507. Transcribed into `source/entries/ch9.ptx`;
42 figures cropped to `assets/ch9-figure-194` … `ch9-figure-235` (.pdf, .svg).
`./scan validate`: clean, every reference has its target.

## What was done

- Pass 1: read the OCR of PDF 431–507 and every page image; manifest in `manifest.md`.
- Pass 2: prose taken from the OCR and checked line by line against the page image;
  italics, small capitals (volume numbers, printed in small-capital roman numerals, are
  written in lower case as other chapters do), accents, Greek and every formula read from
  the image, with zooms wherever a word, a mark or a symbol was in doubt. Page comments
  `<!-- page N (PDF M) -->` at every printed page, including the three figure-only pages
  (PDF 484, 499, 503).
- Figures: cropped with `./scan crop`, each with its printed caption (the "Fig. N." label
  left out, as other entries do) and a `description`. Figures that stand inside a
  paragraph or beside the text are placed after that paragraph, with a comment where they
  stood. Every crop was checked against `./scan lines` so that no caption or text line is
  inside it; about a dozen crops were viewed.
- Pass 3: `./scan validate` clean.

Counts in the source: 42 figures, 71 footnotes, 0 displays (the chapter has no displayed
formula on any page), inline `m` only (PDF 453, 470, 481, 496, 500, 504).

## Judgments for a reviewer

- **Commas that print like points.** In this printing a comma very often looks like a full
  stop at 150 dpi; the zooms (e.g. PDF 451, footnotes †, §: "pigment, but", "This, by the
  way", "Biedermann, W., Ueber …") show worn commas. Following the standing rule on faint
  marks, each such place is read as a comma and carries the comment `The comma prints like
  a point.` Places: PDF 435 ("analogous to,"), 437 ("selects,"), 439 ("xlix,"), 440
  ("chimie synthétique,"), 442/443 ("vol. iv,", "formation,"), 447 ("lumière,"), 448
  ("p. 80,"), 452 ("v,"), 456 ("silica,"), 457 ("(B),"), 465 ("Fig. 214, F"), 475 ("xl,"),
  479 ("vesicles,"), 493 ("pyramids,"), 495 ("run,", "etc.,"), 497 ("here),", "systems,"),
  502 ("rays,"). In PDF 451 they were silently commas after a clear zoom.
- **Fig. 215 caption (PDF 470): "a–e, anatriaenes; d–f, protriaenes."** At 600 dpi the
  letter after "a–" looks like italic *e*, but the drawing's anatriaenes are a, b, c, so
  "a–c" may be meant (or the glyph is a c). Kept as "a–e" with a comment. **Please check.**
- **"cells o the tetrahedron" (PDF 493, line 3):** the page prints "o" with no f; kept as
  printed with a comment. (A missing letter, not a faint mark, so not supplied.)
- **α in PDF 481:** the surface energies are α, β, γ; the glyph of α is the open,
  stemless form, beside β and γ. Read as α (the conventions' a/α rule).
- **Raised decimal point** (conventions: not settled): "(·006–·012 mm.)", PDF 482, kept as
  "·" in prose, as ch2 and ch5 do.
- **Product full stops** in the chemical formula of polyhalite (PDF 453, footnote †):
  `\mathrm{2CaSO_4\,.\,MgSO_4\,.\,K_2SO_4 + 2H_2O}`, following the conventions' `k\,.\,L^{2}`.
- **Italic letter labels** referring to parts of figures ("Fig. 214, *F*", "(*c*)",
  "*aaaa*, *aba*") are `em`; geometric quantities (*P*, *S*, *s*, *F*, *C*, *E*, *b*) are `m`.
- **Footnote marks inside quotations.** PreTeXt allows no `fn` inside `q`. Where the mark is
  printed before the closing quotation mark (PDF 418, 420 twice, 427, 444, 445, 453, 458,
  473, 474, 500), the `fn` follows the `q`, with a comment saying where the mark stood.
- **Footnote running over a page** (PDF 442–443, Carpenter/Huxley): one `fn`, with the
  comment "The footnote runs on to page 423 (PDF 443)".
- **Hyphen kept** in "Zirkular-polarisiertes" (PDF 439, footnote, at a line end; German;
  no other instance in the entry).
- **"3te Lief."** (PDF 473, footnote): "te" is a superscript in the original; written "3te"
  with a comment.
- **Fig. 214 description**, **Fig. 232 description**: the letter labels are described as
  far as they can be read in the crop.
- "e.g." is italic in the footnote on PDF 444 and roman in the text on PDF 445 and 460, 488,
  489; set as printed.
- Running-head-only "sections" were not made divisions (see manifest §2).

## Kept as printed (true misprints or oddities, confirmed on zooms)

- PDF 434, footnote *: "aie" for "are" (broken r); set as "are" with a comment (faint mark).
- PDF 435, footnote †: no full stop at the end ("…p. 262, 1915").
- PDF 448, footnote †: "Phenonemon".
- PDF 452: "a kindred phenomena … has given rise".
- PDF 457, footnote *: no closing parenthesis after "1911."
- PDF 463: "wherever the conditions … was very much the same".
- PDF 471, Fig. 216 caption: "Theel" without the accent that the text has ("Théel", PDF 463).
- PDF 478, footnote *: "V Häcker" with no point after the initial.
- PDF 478, footnote †: first x of "xxx" damaged.
- PDF 482: "myophriscs".
- PDF 443, footnote: speck before "v" and before "Quekett"; speck before "however" (PDF 442).

## References out of the entry (XREF comments)

- PDF 446 fn: "cf. p. 306" → ch7, page 306 (PDF 326).
- PDF 447 fn: "Cf. p. 254" → ch5, page 254 (PDF 274), probably vortex-like diffusion-currents.
- PDF 466: "on p. 314" → ch7, page 314 (PDF 334).
- PDF 466: "from p. 297" → ch7, page 297 (PDF 317); also PDF 490 fn.
- PDF 493: "p. 318" → ch7, page 318 (PDF 338); "p. 329" → ch7, page 329 (PDF 349).
- PDF 458: "our introductory chapter on Magnitude" → `xref ref="ch2"`.
- PDF 476: "quoted on p. 454" → `xref` to `ch9-fn-haeckel-kalk`.

## Targets other entries point to (their XREF comments can now be linked)

- ch5 l. 778, "Fig. 219, p. 464" → `ch9-figure-219`.
- ch14 l. 400, "p. 480", Kepler's De nive sexangula → `ch9-fn-indices`.
- ch12 l. 11 and l. 91, "p. 463" → `ch9-p-agglutinated`.
- ch12 l. 137, "p. 440", orientirte Adsorption → `ch9-p-orientirte`.

## Renumbered divisions

None (the chapter has no divisions). Figures print as 9.1–9.42 under the book's numbering;
every in-text reference keeps the printed "Fig. N" as custom `xref` text.

## Conventions to add

- Commas that print like points: read as commas, with the comment `The comma prints like a
  point.` (standing rule on faint marks; this printing has very many).
- Italic letter labels for figure parts in prose: `em`.
- Footnote mark printed inside a quotation: `fn` after the `q`, with a comment.

## Unreadable

Nothing.
