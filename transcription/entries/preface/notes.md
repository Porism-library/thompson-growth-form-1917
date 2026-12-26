# Notes: Prefatory note (entry `preface`, printed pp. v–vi, PDF 11–12)

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md) and `transcription/conventions.md`
  (its glyph rules do not arise: the note has no mathematics).
- Pass 1: manifest in `manifest.md`. Pass 2: the prose taken from the OCR text and checked
  against the page images line by line, with zooms at 282–600 dpi of every paragraph on
  PDF 12 and the top, middle and foot of PDF 11. Pass 3: `./scan validate` is clean, and
  every reference has its target.
- Page comments: `<!-- page v (PDF 11) -->`, `<!-- page vi (PDF 12) -->`.
- No displays, footnotes, figures, numbered items, macros or xml:ids were added.

## OCR errors corrected (the page shows the right word)

"T am" → "I am" (PDF 11; also "T owe" → "I owe", PDF 12); "EH. B. Wilson" → "E. B. Wilson";
"(835—7)" → "(335—7)"; "Schifer" → "Schäfer"; "(figs. 388-93, 101, £02)" →
"(figs. 388–93, 401, 402)"; "Paleontology" (Zittel's) → "Palaeontology" as printed;
"(804, 305)" → "(304, 305)"; "Hapert-mental" → "Experimental"; "§. Spon" → "S. Spon";
"orte" → "one"; "D.Se." → "D.Sc."; "preface”?" → "preface" (closing quote only).

## Judgments for a reviewer

- **Dashes in figure ranges (PDF 12).** The page prints two lengths: a long dash in
  "figs. 42—51", "(335—7)", "(figs. 127—9" (set as `<mdash/>`) and a short one in
  "figs. 388–93" (`<ndash/>`). Kept as printed. The dash in "figs. 339–346" is almost
  invisible (a faint short stroke in a wide gap, likely a worn long dash); set as
  `<ndash/>` with a comment. A reviewer may prefer one dash for all ranges (see
  "Conventions to add").
- **Signature block (PDF 12).** Set as three plain paragraphs (name; "University College,
  Dundee."; "*December*, 1916."), with a comment describing the flush-right capitals and
  small capitals of the original. Capitals and small capitals are typography, so the
  words are in ordinary case: "D'Arcy Wentworth Thompson." The name is not an `author`
  element, since the preface is not an article and the job lists no authors.
- **Drop capital** "T" of "This" and the capitals of the heading: typography; written in
  ordinary case.
- **"Homer," (PDF 11).** A small mark above the comma, like a superior mark; there is no
  footnote on the page, so it is taken as a speck and noted in a comment.
- **Specks** below "lastly," and a dot in the left margin before "so)" (PDF 11), and a
  mark in the left margin before "mental Embryology" (PDF 12): not the book's; ignored.
- **"Invertebrate" (PDF 12).** The italic v of this font looks like "rv"/"r"; read at 600
  dpi as v.
- **Italics.** Only the book/journal titles and "December" are italic. "Foraminifera",
  "Radiolaria", "Challenger" on PDF 11 are roman, checked on a zoom.
- **"Thomson and Tait."** Printed in roman inside double quotes with the full stop inside;
  kept as `<q>Thomson and Tait.</q>`, not `pubtitle`, since the page does not italicize it.
- **"the following:—" and "London:—"** set as a colon followed by `<mdash/>`.

## Looks wrong in the original

Nothing that changes the sense.

## Renumbered divisions

None.

## Conventions to add

- Ranges of figure numbers: the book prints both long and short dashes; this entry keeps
  `<mdash/>` / `<ndash/>` as printed. A reviewer may wish to fix one choice for the book.
- Signatures at the end of prefaces: plain paragraphs, in ordinary case.
