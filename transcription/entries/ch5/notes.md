# Notes: ch5, Chapter V, The forms of cells

Printed pages 201–276, PDF 221–296. File: `source/entries/ch5.ptx`.

## What was done

- Pass 1: read every page image (PDF 221–296) with its OCR text; manifest in
  `manifest.md`.
- Pass 2: transcribed the whole chapter, from the heading on PDF 221 to the last line of
  PDF 296 (Chapter VI begins on PDF 297). Prose from the OCR, checked line by line against
  the page images; italics, quotations and footnote marks from the images; every formula
  from zooms (`transcription/entries/ch5/zoom/`). There are 76 page comments, one for each
  printed page, 37 figures (Figs. 60–96, cropped as `assets/ch5-figure-60` … `-96`, each
  with a description), 46 footnotes, 7 displays (PDF 227: 2; 241: 1; 246: 1; 281: 3), and 1 table.
- Pass 3: `./scan validate` is clean, and every reference has a target.
- No macros were added to `main.ptx`.

## Structure

- The chapter has no subheadings, so it has no sections. Running heads ("Of surface energy",
  "Of spiders' webs", and so on) are left out. Where the page leaves an extra line of
  space between paragraphs with no heading, a comment says so (PDF 225, 228, 229, 234, 245,
  247, 249, 251, 255, 259, 260, 266, 270, 284, 286, 290, 296).
- Figures that print only "Fig. N." get an empty `<caption/>`, as ch17 does. Captions that
  are printed are transcribed in full. Each figure is placed after the paragraph in which
  it stands or which it interrupts.
- Small type: the paragraph on Cuvierina (PDF 278) is set in small type. It is an ordinary
  `p` with a comment, as in ch13, ch16 and ch17.
- The table on PDF 295 is a bare `tabular` (it is unnumbered and untitled). The brace under
  its heading is not reproduced.

## Cross-references

Within the entry (an `xref`, `text="custom"`, to an `xml:id` given for the purpose):
- "p. 272" (footnote, PDF 264) → `ch5-p272-fluid-crystals`, the paragraph on PDF 292 about
  fluid crystals and blood-corpuscles.
- "p. 223" (PDF 272 and PDF 291) → `ch5-p223-catenoid`, the paragraph that runs from p. 222
  over p. 223 (Plateau's oil-globule: the catenoid, and the nodoid with dimpled ends).
- "p. 233" (PDF 278) → `ch5-p233-droplet`, the paragraph on the small droplet formed in the neck.
- "p. 236" (PDF 274) → `ch5-p236-notching`, the paragraph on PDF 256 about the notching of the rim.
- Chapter references: "our chapter on Adsorption" (PDF 261) and "the next chapter"
  (PDF 267, about a ciliated ridge as a point d'appui) are `xref`s to `ch6`.

Into other entries (printed words plus an XREF comment):
- "Cf. infra, p. 306" (PDF 233) → ch7, page 306 (PDF 326).
- "Cf. p. 32" (PDF 235) → ch2, page 32 (PDF 52).
- "Fig. 219, p. 464" (PDF 275) → ch9.
- "cf. infra, p. 590" (PDF 279, footnote) → ch12, page 590 (PDF 610).
- "p. 165 (footnote)" (PDF 284) → ch4, page 165 (PDF 185).
- "Cf. supra, p. 129" (PDF 294) → ch3, page 129 (PDF 149).
- Vague references are left as words: "another chapter", "a subsequent chapter" (Leduc,
  PDF 279), "the next chapter" (froths, PDF 284). The last one probably means ch7, the
  first chapter on tissues, not ch6 (Adsorption), so it is not linked.

## Renumbered divisions

None.

## Judgments for a reviewer

1. **PDF 262, `p_c`.** "P = p_c + (T/R + T′/R′)" and "p_c any extraneous pressure". At
   900 dpi the subscript looks like an italic c (an open bowl with no bar). It may be an e
   ("external"). Lower on the same page the extraneous pressure is printed p_n twice
   (clear). Transcribed `p_c`, with a comment. This changes the notation, so a person
   should look at it.
2. **PDF 285–286, α.** "cos α = (T_fw − T_wp)/T_fp" and "at the angle α already referred
   to". At 600 dpi the letter is round and has no straight stem, so by the conventions' test
   it is α. Transcribed `\alpha`.
3. **PDF 285, the cos α fraction** is set in the line of text, at the start of a line,
   not centred. It is kept as inline `<m>` with `\dfrac`, not made a display.
4. **PDF 227, the second display** begins with "=" (it continues E = ...). It is kept as
   printed, a display that starts with the relation.
5. **PDF 281, "Now if r < r′, t/r > t/r′."** "Now if" stands at the left margin and the
   relations are centred on the same line. "Now if" is prose and the rest is a display.
   Both relation signs were zoomed: < and >.
6. **Raised decimal point** (conventions: not settled). In mathematics it is `{\cdot}`
   (`0{\cdot}27R`, PDF 246). In prose and in the table it is the character "·" (1·8 and 2·2 on
   PDF 260; 1·25% in the description of Fig. 95; the table on PDF 295), as ch12 and ch16
   write it.
7. **Product full stop** (PDF 227): `S\,.\,\Sigma t\rho`, following conventions.md.
8. **Footnote marks inside quotation marks** (PDF 221 Graham; PDF 271 Lankester; PDF 275
   Brady; PDF 289 Mackinnon). PreTeXt allows no `fn` inside `q`, so the note is hung just
   after the closing quotation mark, with a comment. On PDF 221 and 271 the full stop that
   the page prints inside the quotation marks then follows the note, outside them.
9. **Footnotes running over a page** (PDF 261–262): one `fn`, with a comment at the place
   where the page turns.
10. **Small capitals** in volume numbers (CLI, XXIII, ...) are written in lower case
    (cli, xxiii), as ch1 does.
11. **Faint or broken marks**, read at their sensible readings, each with a comment:
    PDF 225 footnote "so acts" (a speck between the words); PDF 279 footnote "cellulaires"
    and "Poggend." (broken letters); PDF 280 "physikalischen", "Plankton", and in the last
    sentence "regular", "a", "Worthington", "beautifully" (broken type); PDF 292 footnotes
    "Proc. Roy. Soc." (printed "Proc R y. Soc.") and "p. 969" (no full stop seen); PDF 295
    "Acetic" (a macron-like mark over the e).
12. **Library stamp** on PDF 273 beside Fig. 82: it is not the book's. It is left out of
    the crop and mentioned in a comment.
13. **Hyphenation**: words broken at line ends are joined in the form the chapter uses
    elsewhere (e.g. "surface-tension" keeps its hyphen, "semifluid" is closed up, as both are
    printed mid-line). "surface-shrinkage" (PDF 226, broken after "surface-") keeps the hyphen.
14. **Figure crops** are cut to the drawing and its panel letters, without the "Fig. N."
    label. Fig. 82's crop leaves out the library stamp.

## What looks wrong in the original (kept as printed)

- PDF 229: "the following words of Mach's*."
- PDF 279, footnote: unbalanced parentheses around the Bénard references; "E. H. Weber."
  with a full stop before "Poggend. Ann."
- PDF 287, footnote †: "1914 p. 293" (no comma).
- PDF 295, table heading: "fig. *a*" (italic) beside "fig. c" (upright).

## Conventions to add

- **Small type**: an ordinary paragraph preceded by `<!-- Set in small type in the original (PDF N). -->`
  (the practice of ch13, ch16 and ch17; conventions.md does not yet say so).
- **Figures with no printed caption**: `<caption/>`, the printed number only in the
  `Original` comment (as ch17).
- **Raised decimal point in prose and tables**: the character "·" (1·8), `{\cdot}` only
  inside `m`. This is the existing practice of ch12 and ch16. It stays open with the conventions'
  unsettled rule.
- **Page references to the chapter itself** go to a paragraph given an id of the form
  `chN-pPAGE-topic`, with a comment saying which reference it serves.
