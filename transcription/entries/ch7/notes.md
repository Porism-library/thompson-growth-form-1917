# Notes: ch7, Chapter VII, The forms of tissues or cell-aggregates

Printed pp. 293–345, PDF 313–365. File: `source/entries/ch7.ptx`. Figures:
`assets/ch7-figure-99` … `ch7-figure-135` (.pdf and .svg).

## What was done

- Pass 1: read the OCR (`./scan pagetext`) and the page image of every page, 313–366
  (366 only to confirm where chapter VIII begins). Manifest in `manifest.md`.
- Pass 2: prose from the OCR checked line by line against the page images; every formula,
  every italic word, every footnote and every doubtful mark read on zooms (300–800 dpi;
  zooms in `zoom/`). Page comments `<!-- page N (PDF M) -->` at every printed page; where a
  footnote runs over a page, `<!-- footnote continues on page N (PDF M) -->` inside the `fn`.
- 37 figures (Figs. 99–135) cropped by hand, drawing only (label and caption left out, the
  caption transcribed in `caption`); each has a `description`. Crops were checked by zooming the
  same box; 107, 112, 114 and 121 were re-cropped after the check (a slice of text or of the
  drawing had been caught or cut). Uncaptioned figures have `<caption/>`, as in ch11 and ch14.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No macros added to `main.ptx`.

## Counts

- Figures 37; footnotes 45; displays (`md`) 9: PDF 314 (2), 316 (3), 321 (1), 338 (2), and
  on 351 four (`AabX` two lines, total area, derivative, the two-line θ value). Checked against
  the pages: every formula set on its own line is an `md`, except as said under Judgments (351
  short lines, 344 table).
- Two `tabular`s: the olive-oil tensions (PDF 316) and the table of hexagonal zones (PDF 344).

## Judgments for a reviewer

- **PDF 351, the proof for the bee's cell.** The lines "Then, AC = 2a cos 30° = a√3.", "And
  VX = a/sin θ (…)", "Therefore the area of the rhombus VAXC = a²√3/2 sin θ.", "Let the angle
  NVX … = θ …" begin with words and are set as short indented paragraphs; I made them `p`s with
  inline math. "And the area of AabX = … / = …" has an aligned second line, so it is a two-row
  `md` with "And the area of" as text before it. "that is when θ = 54° 44′ 8″ / = ½ (109° 28′ 16″)"
  likewise has an aligned continuation and is a two-row `md`.
- **PDF 344, zones table.** "For one zone 6 = 2 × 3 = 3 × 1 × 2," and four more lines, with ditto
  marks (,,) for "For": set as a `tabular` with the formulas in `m`, ditto marks kept as ",,".
  A reviewer may prefer an `md`.
- **PDF 338**: "Therefore  cos dop = ⅓, and cos aod = −⅓." — "Therefore" stands at the left
  margin of the display line; written as text before the `md`.
- **PDF 351**: in "when cos θ = 1/√3" the θ is broken (no bar) and looks like a 6 (zoom
  `p351-cos6`); read θ, with a comment.
- **Small type** PDF 343–344 ("While the formation of an hexagonal pattern …" to "… = 1951†.")
  marked with `<!-- Small type begins/ends -->` comments, as ch11 does.
- **Quotations holding a footnote mark** (PDF 325 "orthogonal trajectories†", 343 Cushman,
  352 Darwin/Huber "hive-bee*.", 353–354 Buffon with two notes, 361–362 Wilson with a quotation
  inside a quotation): PreTeXt allows no `fn` inside `q`, so these use `<lq/>`…`<rq/>` (and
  `<lsq/>`…`<rsq/>`), which keeps each mark where the page prints it.
- **Lami's Theorem** (PDF 316) is a quotation in the running text, in italic inside quotation
  marks, not a set-off statement; kept as `<q><em>…</em></q>` in the paragraph, not a `theorem`.
- **Raised decimal point**: written `1{\cdot}732`, `0{\cdot}907` in math and "·866" in prose,
  following conventions.md (marked "not settled" there). Product stop `d^{2}\,.\,\pi/4`,
  `(n\,.\,\delta)^{2}`, `9/10\,.\,n^{2}`, `a/2\,.\cot\theta` (PDF 344, 351).
- **Roman numerals** of volumes, printed in small capitals, are written lower case (xi, xxxiii),
  as in the other entries.
- The dot leaders of the PDF 316 table are kept as "...".

## Unreadable

- PDF 349, footnote * (Maraldi, *Mém. Acad. Sc. Paris*, 1712): the middle figure of the page
  number is broken (zoom `p349-p299`, 800 dpi): upper loop clear, lower part gone. Read "299";
  could be 289. `UNREADABLE` comment in the file.

## Faint or broken marks (kept at their sensible reading, with comments)

- PDF 315 fn: "surface), that" — the mark shows as a point; read comma.
- PDF 316: "relative magnitudes, of the three sides" — mark shows as a point; read comma.
- PDF 326 fn †: "1887" with its second figure damaged.
- PDF 327 fn *: a speck before "(footnotes)".
- PDF 343 fn *: "1897, 1901, 1916" — the mark after 1901 shows as a point; read comma.
- PDF 346: a stray dot after "corals," ("corals,. the").
- PDF 350: a stray mark after "in" ("in' Koenig's"); fn †: broken r in "Berlin".
- PDF 354 fn †: broken e in "Bee's" (OCR "Bec's"); last figure of "p. 259" broken.
- PDF 358: "angle: —which", the dash short and faint; written `<mdash/>`.
- PDF 359: a blot over the comma of "for instance, of".
- PDF 361 fn: "Journ. of Morphology, x" — comma (as in the Wilson note on 362).

## Looks wrong in the original (kept as printed)

- PDF 329: "tbat" for "that" — confirmed at 600 dpi (zoom `p329-tbat3`): the h is broken into a
  b-like shape. Kept, with a comment.
- PDF 354 fn †: "Ann. Mag. Nat Hist." — no point after "Nat"; kept.
- PDF 352 fn *: "Biol. Centralbl. xxxiii, … 1903" — as printed.
- PDF 354: "plûtot" (in the Buffon quotation) — as printed.

## References

- Within the chapter: p. 299 → `ch7-p-partition-radius`; p. 300 → `ch7-p-nostoc`;
  p. 310 → `ch7-p-polar-furrow`; all figures by `xref text="custom"` with the printed words
  ("Fig. 114, B", "Fig. 135, 1–3").
- To other entries, as `<!-- XREF -->` comments: p. 265 (ch5, PDF 285, Heliozoan angle of
  contact), p. 221 (ch5, PDF 241, cylinder and spherical cap), p. 259 (ch5, PDF 279, Bénard's
  tourbillons), p. 4 (ch1, PDF 24, Conklin), pp. 157 (ch4, PDF 177) and 348 (ch8, PDF 368)
  footnotes, Fig. 155 (ch8).
- "the next chapter" (PDF 363) is an `xref` to `ch8`.

## Renumbered divisions

None (the chapter has no divisions).

## Conventions to add

- Degrees: `<degree/>` in prose, `^{\circ}` in math; minutes and seconds as `'` and `''` in math
  (`109^{\circ}\, 28'\, 16''`), also when the angle stands in prose.
- A footnote mark inside a quotation: `<lq/>`/`<rq/>` (and `<lsq/>`/`<rsq/>`) instead of `<q>`.
- Ditto marks in tables written ",,".
