# Notes: Epilogue (entry `epilogue`, pp. 778–779, PDF 798–799)

## What was done

- Pass 1: read both page images beside the OCR text (`./scan pagetext 798 799`); manifest in
  `manifest.md`. The entry is seven paragraphs of prose: no mathematics, displays,
  figures, footnotes or cross-references.
- Pass 2: wrote `source/entries/epilogue.ptx` from the OCR text, checked line by line
  against the page images and zooms (`zoom/`). Page comments for p. 778 (PDF 798) and
  p. 779 (PDF 799). Line-end hyphens joined: "treat-/ment", "com-/prehension".
- Pass 3: `./scan validate`: clean, every reference has its target.
- No macros added to `main.ptx`, and no figures.

## OCR errors corrected from the image

"zravra ya pav Ta yiyvwokopeva" → πάντα γα μὰν τὰ γιγνωσκόμενα (accents read on a zoom at
527 dpi: acute on πάντα and κόμενα, grave on μὰν and τὰ); "vesterday" → "yesterday";
"Provengal" → "Provençal"; "régle" → "règle"; "voute" → "voûte"; "pourquoi" kept;
"In (God's" → "In God's"; "©  (79)" is the running head and page number 779, left out.

## Faint marks (sensible reading, commented in the source)

- PDF 798, line 5: a raised speck after "fundamental)" (OCR "). of"): left out as a stray
  mark.
- PDF 799, line 13: a raised tick after "Mathematics;": left out as a speck.
- PDF 799, line 8: broken opening bracket in "(as": read as "(".

## Looks wrong in the original (kept as printed)

- PDF 798: "Hic artem remumque repono." Virgil (Aen. v. 484) has "caestus artemque
  repono"; the page prints "artem remumque", kept.
- PDF 799: capital "In" in "prepared In God's eternal store." (a verse line's capital in
  the original poem), kept.

## Judgments for the reviewer

- PDF 798, 799: the italic Latin phrase and the italic Greek phrase are `<foreign
  xml:lang="la">` / `<foreign xml:lang="grc">` rather than `<em>`; they print italic. The
  French quotations (roman in the original) are plain text inside `<q>`.
- PDF 798: "In the beginning of this book I said ..." alludes to the Prefatory note
  (`preface`) without citing a page, so I made no `xref`.
- PDF 799: the Isaiah words after "saying:" are roman with no quotation marks on the page,
  and are kept that way.
- PDF 798: the Verhaeren lines are run into the prose with "Qui" capitalised, as printed.

## Renumbered divisions

None.

## Conventions to add

- Greek and Latin phrases in the prose: `<foreign xml:lang="grc">` / `<foreign
  xml:lang="la">` (suggested; other entries may have chosen `<em>`).
