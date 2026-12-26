# Notes: ch4, Chapter IV, On the internal form and structure of the cell

PDF 176–220 (printed 156–200). Prose, with 67 footnotes (many in French, German and
Latin, one with Greek), 19 figures (Figs. 41–59), one passage in small type, and a little
mathematics (μ, F, F_a, F_b, CO₂) on PDF 202–204 and 208. No displayed formulae (display
count 0 on every page).

## What was done

- Pass 1: read the OCR of PDF 176–220 beside each page image; manifest written
  (`manifest.md`).
- Pass 2: prose from the OCR, checked against each page image; every footnote block read
  on a 300-dpi zoom (`zoom/p176fn.png` … `zoom/p219fnB.png`), and zooms of doubtful places
  (PDF 184, 187, 192, 202–204, 206). F_a, F_b read on zooms (PDF 202, 203, 204): the
  subscripts are italic a and b throughout. Italic words as `<em>`, titles of books and
  journals as `<pubtitle>`, quotations as `<q>`/`<sq>`. Small-capital roman volume numbers
  in lower case (ii, xxiv, lxxxiv), as the other chapters do. Page comments at every
  printed page.
- Figures: 19 crops (`assets/ch4-figure-41` … `ch4-figure-59`; file number = printed
  figure number), each checked on its PDF, with a `description`. Figs. 42–51 are printed
  in pairs with their numbers only: each pair is a `sidebyside` of two `figure`s with empty
  captions. Figs. 58 and 59 likewise, with their captions.
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Judgments for the reviewer

- **The epitome of mitosis** (PDF 193–196): eight paragraphs numbered "1." … "8.", cited
  later as "par. 1", "par. 2", "par. 3", "par. 5" (PDF 198, 199). Kept as plain `p`s with
  the printed numbers as text and ids `ch4-par-1` … `ch4-par-8`; each "par. N" is an
  `xref` with custom text. Paragraph 1 (PDF 193) and paragraphs 4 and 6 run on past the
  figures that interrupt them; the figures are placed after the paragraph.
- **Small type** (PDF 192): the two paragraphs "But here we touch the brink…" and
  "Nevertheless, histological study…" are set in small type in the body (not a footnote;
  they have footnotes of their own). Plain `p`s between the comments "Set in small type in
  the original" and "End of small type", as ch13 and ch16 did.
- **Footnote in a caption** (PDF 209): the caption of Fig. 58 ends with the mark †.
  PreTeXt allows no `fn` in a caption, so the footnote (Coe, ch4-fn-49) hangs on the
  citation "Figs. 58" in the text of p. 188 (PDF 208), with comments at both places.
- **Newton's quotation** (PDF 178) contains a footnote mark; a `q` may not hold an `fn`,
  so this quotation is written with `<lq/>` … `<rq/>`.
- **Footnote marks inside quotation marks**: where the page prints the mark before the
  closing quotation mark (and before the full stop), the footnote follows the `q` and a
  comment records the printed order (as ch1 does).
- **Ellipses**: the tight dots of the original ("partout...il", "d'eau...Evidemment",
  "structure,...", "background...and") are `<ellipsis/>`. "form...." (PDF 184) is written
  "form.<ellipsis/>".
- **References to other chapters**: "a later chapter" (PDF 176) → `ch5` (The forms of
  cells); "a former chapter" (PDF 180, on minute organisms) → `ch2` (On magnitude);
  "another chapter" on adsorption (PDF 212) → `ch6` (A note on adsorption); all as
  `xref`s with the printed words. "another chapter" on the cell-wall (PDF 217) is left as
  plain text: the target is not certain (probably ch5 or ch7).
- **References into other entries**: "fig. 97" (PDF 187) → `<!-- XREF: ch6, Fig. 97 -->`
  (the survey puts Fig. 97 on PDF 305); "Cf. p. 660" (PDF 185, footnote) →
  `<!-- XREF: ch15, page 660 (PDF 680), probably the passage on the yolk of the bird's egg -->`.
- **Page references inside the chapter**: "Cf. footnote, p. 187" (PDF 197) → `xref` to
  ch4-fn-45 (the † footnote of p. 187 on surface charges); "vide supra, p. 181" (PDF 207)
  → `xref` to the paragraph `ch4-p-lillie` holding Lillie's remark on p. 181; "Fig. 41,
  p. 169" in the caption of Fig. 57 → `xref`s to ch4-fig-41.
- **Wider spaces** between paragraphs (PDF 184, 188, 196, 201, 205, 206, 208, 210, 213,
  214, 216): ordinary paragraphs, each preceded by a comment. The survey mentions italic
  subheadings in some chapters; this chapter has none.
- **Hyphenation at line ends** joined after the entry's own usage: "intracellular",
  "meshwork" (also mid-line on PDF 186), "achromatin", "surrounding", "usefulness",
  "spermatozoon", "effectuated", "delimination", German "Molekularstructur",
  "vorgebildet", "Lebenseinheiten", "Gesammtlebensprocess", French "catégoriquement",
  "consistance", "interprétations"; across the page turn PDF 182/183 "Magne-/tischen"
  joined as "Magnetischen" (comment in the file). Kept hyphenated: "surface-tension(s)",
  "cell-body", "cell-substance", "sponge-work", "sub-divides", "semi-fluid" (all printed
  so mid-line or in compounds the chapter hyphenates).
- **Organism names**: printed italic and kept so: Ascaris megalocephala, Fundulus,
  Euglypha, Chaetopterus, Actinophrys, Actinosphaerium, Actinophrys sol, homunculus.
  Printed roman and kept so: Hydra (PDF 184, checked on a zoom), Amoeba, Cerebratulus
  (caption and footnote, PDF 209), Protozoa, Infusorian.
- "Arch. de Biol. lx, p. 515, 1889" (PDF 185, footnote): small capitals LX on the zoom
  (perhaps a misprint for ix); kept as printed.
- "pp. 369—402" (PDF 212): printed with a long dash; written as an `ndash` range like all
  the others.
- "The Cell, etc." in footnotes: italic sometimes includes "etc." (PDF 179) and sometimes
  not (PDF 180, 199); the `pubtitle` follows the italic each time.
- Greek: ἡ ἀρχὴ τῆς κινήσεως (PDF 178), μίτος (PDF 190), copied with accents and
  breathings from the zooms.

## OCR errors corrected (the page is right)

PDF 176 "Moise" → Moïse, "L'ceuf" → L'œuf; 177 "Biitschli" → Bütschli, "Hizelle" →
Eizelle, "1s imotion" → is *motion*; 178 "spht" → split, "eflects" → effects, "Jgnorato"
→ Ignorato; 179 "Nageli" → Nägeli, "hildet" → bildet, "£45" → 445; 180 "Briicke" →
Brücke, "Jebenden" → lebenden; 181 "Beitriige" → Beiträge; 182 "zpso" → ipso; 183
"aLuseo" → Museo, "xivt" → xlvi; 186–209: "ego" → egg, "fil ngs" → filings, "suiface" →
surface, "svtu" → situ, "sv generis" → sui generis, "Ii the" → If the, "night" →
might, "igs." → Figs., "ave told" → are told, "clifferences" → differences, "peripherv"
→ periphery, "Iying" → lying, "Lilhe" → Lillie, "ferm" → form, "hy" → by, "pomting" →
pointing, "les" → lies, "ding" → during, "Byjerknes" → Bjerknes, "A.B.Lamb" → A. B.
Lamb, "Ewp." → Exp., "nuelei" → nuclei, "Huglypha" → Euglypha, "alvreolata" →
alveolata, "W. B." → W. R. (Coe), "poies" → poles; 210–220: "evlindrical" →
cylindrical, "Hntw." → Entw., "sav" → say, "asvimmetry" → asymmetry, "Plateaw's" →
Plateau's, "vereot" → *vereint*, "biolcgy" → biology (see below).

## Faint or broken marks kept at their sensible reading (comments in the file)

- Worn commas printing as full stops where the sentence runs on: PDF 184 "spherical,",
  187 "p. 56,", 191 "cell*,", 193 "nucleus,", 197 "uniform,", 200 "unstable,", 201
  "across,", "these,", 202 "force,", 204 (eight on the page), 208 (several), 211
  "nuclei,", 212 "division,", "that,".
- PDF 177 "essais": the second s is broken and prints as a raised mark.
- PDF 185 "greater": the r is broken ("gieater" in the OCR).
- PDF 190 a speck after "of"; 191 a speck after "peu"; 201 a speck in "probable that";
  219 a speck after "individual".
- PDF 220 "biology": the o is broken and looks like c.

## Renumbered divisions

None.

## Conventions to add

- Small type in the body: plain paragraphs between comments (already the practice of
  ch11, ch13, ch16).
- A footnote mark printed in a figure caption: the footnote is hung on the first citation
  of the figure in the text, with comments at both places.
- A quotation that holds a footnote is written with `<lq/>` … `<rq/>`.

## Looks wrong in the original

Nothing confirmed. Possible misprints kept as printed: "Arch. de Biol. lx" for 1889
(PDF 185); "Cf. Loeb, Am. J. of Physiol. vi, p. 432, 1902.;" with both full stop and
semicolon (PDF 211).
