# Notes: ch1, Chapter I, Introductory

Printed pp. 1-15, PDF 21-35. File: `source/entries/ch1.ptx`.

## What was done

- Pass 1: read the OCR text (`./scan pagetext 21 35`) and every page image; manifest in
  `manifest.md`.
- Pass 2: transcribed the whole chapter, from the heading "CHAPTER I / INTRODUCTORY" to
  the end of the text on p. 15 (PDF 35; the rest of that page is blank, and Chapter II
  begins on PDF 36). Prose from the OCR, checked against the page images; italics, Greek,
  accents and doubtful punctuation checked on zooms (in `zoom/`). A page comment marks
  where each printed page begins.
- Pass 3: `./scan validate` is clean, and every reference has its target.

Contents: 21 paragraphs, 23 footnotes (`ch1-fn-1` ... `ch1-fn-23`), no displays, no
mathematics, no figures, no tables, no divisions. No macros added to `main.ptx`.

## Structure

- There are no headings inside the chapter. The topics in the running heads ("The final
  cause", "Of teleology and mechanism", "Of dynamical morphology", "Of matter and energy")
  are only running heads, as the survey says, and are left out.
- p. 10 (PDF 30): an extra line of space before "The terms Form and Growth...", with no
  heading. PreTeXt has nothing for a break with no heading, so it is a comment only.
  **Reviewer:** decide whether this should be shown.
- p. 13 (PDF 33): "Like other fluid bodies..." starts at the left margin with no indent,
  so it goes on with the paragraph from p. 12.

## Footnotes inside quotations

PreTeXt does not allow `fn` inside `q`. Eight footnote marks are printed inside a closing
quotation mark (fn-7, 9, 11, 12, 13, 14, 15, 22: PDF 24, 25, 26, 27, 30). In each case the
`fn` comes right after `</q>`, with a comment saying where the page puts the mark. Where
the mark comes before a full stop inside the quotation ("milieu†."), the full stop stays
inside the `q` and the note follows the quotation.

## Cross-references

- p. 4 fn * (PDF 24) "Cf. p. 162." -> `<!-- XREF: ch4, page 162 (PDF 182), ... -->`. What
  exactly it points to on that page is not settled ("probably" in the comment). PDF 182
  talks about mechanism and colloids. Maybe the passage on p. 161 that runs over.
- p. 7 fn † (PDF 27) "Helmholtz, infra cit., p. 9" -> `xref` to `ch1-fn-18` (the Helmholtz
  footnote on p. 9), link text "p. 9".

## Judgments a reviewer should check

- Greek, from 600-dpi zooms, as precomposed polytonic Unicode: τέλος (twice, PDF 24),
  ἐντελέχεια and δύναμις (PDF 24 fn ‖), Θεὸς ἀεὶ γεωμετρεῖ (PDF 28; Θεὸς has no breathing
  printed), ἀρχὴ γὰρ ἡ φύσις μᾶλλον τῆς ὕλης (PDF 35). The δύναμις zoom was small. Its
  accent was read as acute.
- "aeque" (PDF 23 fn *): a and e touch, as they do in "quaepiam" on the line above. I read
  it as two letters, not the ligature æ. Similarly "chemiae" (PDF 21).
- Faint punctuation, kept at the sensible reading with a comment: "many years ago," (PDF 27
  fn †; could be a full stop); "in this at least, that" (PDF 29 fn *). Also without
  comments: "Concepts," (PDF 21 fn), "Lettres inédites," (PDF 25 fn §).
- Broken letters, transcribed as the word they belong to: "Forms" (PDF 24 fn ‡, printed
  with a broken r so that it looks like "Foims"); "la" (PDF 30, broken l); "which" (PDF 22,
  broken c). Specks left out: "need scarcely" (PDF 26), "must be" (PDF 29 fn), "symbol for"
  (PDF 31), "discussing the" (PDF 27).
- "van't Hoff" (PDF 21) is printed without a space.
- "sine quâ non" (PDF 26) has a circumflex. "quà e là" (PDF 24 fn †) has a grave on qua.
- Line-end hyphens joined: philosopher's, mechanical, physiology, complexity, purpose,
  antecedents, metaphysician, similitude, assertiveness, molecules, stereometry, repulsions,
  operation, processes, abbreviate, transmission, conventional, mathematical.
  "inter-molecular" (PDF 32) is split at a line end, and the entry has no other instance;
  written "intermolecular".
- Italic book and journal titles are `pubtitle`, and so is Bacon's *de Augm.* (PDF 24).
  Oken's *Naturphilosophie* (PDF 24) is `em`, since it is not clearly a book title.
  Article and lecture titles printed in roman (On Terminal Forms of Life; Conservation of
  Forces applied to Organic Nature; On Artificial Calculi) are plain text.
- Roman volume numbers printed in small capitals are written in lower case (xix, xx, xviii,
  xiii, iv, xxxiii, vi, i, vii).
- Ellipses kept as printed dots: "finales...," (PDF 23), "utile...et" (PDF 25),
  "......it is illogical" (six dots, PDF 27).
- Foreign quotations (German, French, Italian, Latin) are not marked `foreign`, because
  PreTeXt would set them in italic where the page has roman. Italic ones are `em`.
- Apostrophes are typed as plain ASCII '.

## Looks wrong in the original (kept as printed)

- "many mens' minds" (PDF 27).

## Renumbered divisions

None.

## Conventions to add

- A footnote mark printed inside a closing quotation mark: the `fn` goes right after `</q>`
  (and after the full stop if the stop is inside the quotation), with a comment.
- Small-capital roman volume numbers in citations: lower case (xix).
- Polytonic Greek: precomposed Unicode, not marked `foreign`.

## Render risks

Polytonic Greek must survive the PDF build (needs a font with polytonic Greek). Not
built here.
