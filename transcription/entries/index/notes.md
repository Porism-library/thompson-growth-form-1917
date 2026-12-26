# Notes: Index (entry `index`, printed pp. 780–793, PDF 800–813)

## What was done

- I read the OCR of all 14 pages with `./scan pagetext`. Then I checked every column against 300-dpi zooms, four per page, half a column each. I zoomed to 600 dpi wherever a digit or a mark was in doubt. Every page number in the file was read off the image, not taken from the OCR.
- Markup: each letter group is one `<p>` holding a `<ul cols="2" marker="">`, one `<li>` for each entry that begins at the left margin of a column. Turnover lines (indented) are joined to their entry. A letter group that runs over a page turn stays one list, with the `<!-- page N (PDF M) -->` comment inside the list at the turn. PreTeXt's own index machinery (`idx`) is not used: this is the original's printed index, kept as text.
- The root `xml:id` stays `book-index`, from the placeholder. No other ids were added.
- I left out the running heads ("INDEX", page numbers), the signature marks at the foot of PDF 805 ("T. G." / "50") and PDF 809 ("50—3"), and the library stamp on PDF 813. The printer's imprint at the foot of p. 793 is kept as a closing paragraph ("Cambridge: Printed by J. B. Peace, M.A., at the University Press"). It is set in capitals and small capitals on the page and is transcribed in ordinary case.
- `./scan validate`: clean, every reference has its target.

## Page numbers in the index: not linked

The entries cite printed pages, about 3,000 of them, across every other entry. They are kept as plain text, not given `xref`s or one `<!-- XREF -->` comment each. A comment at the head of the file says so: the numbers are printed page numbers, and PDF page = printed page + 20. Each entry's `<!-- page N (PDF M) -->` comments are enough for a later script to link them all at once if the book wants that. **Reviewer: confirm this departure from rule 4 is acceptable for an index.**

## Corrections to the OCR (the page image is followed; listed so a reviewer can spot-check)

Acantharia 458 (OCR 455), PDF 800. Antheridia 303 (308), PDF 800. Anaxagoras 8, PDF 800. Calman, T. W. 149 (number missing in OCR), PDF 802. Galen 3, 465 (38), PDF 805. Haeckel … 455, 457 (4), PDF 805. Jamin, J. C. 418 (missing), PDF 806. Koch, G. von 423 (428), PDF 806. Leslie 163 (168), PDF 807. Light, pressure of 48 (45), PDF 807. Maupertuis 3, 5 (38, 5), PDF 807. Mensbrugghe … 298 (295), PDF 808. Nerita 522, PDF 808. Pauli 211, 434 (484), PDF 809. Prévost 18 (15), PDF 809. Riccia 372, 403, 405 (408, 405), PDF 810. Sohncke 202, PDF 811. Spirogyra … 275, 287, 289 (201, 209), PDF 811. Splashes 235, 236 (286), PDF 811. Tait 35, 43 (48), PDF 811. Weber … E. H. and W. E. 30 (I. H.), PDF 812. Whitman … 193, 194 (198), PDF 812. Fusulina 593, PDF 804. Pfeffer 111, PDF 809. Pteris 409, PDF 809. Browne … 733, PDF 801. Bourrelet … 470, PDF 801. Eight cells, Einstein, Hight/Kinstein (OCR), PDF 804. All the accented names were read on the image.

## Looks wrong in the original (kept as printed, zoomed to confirm)

- PDF 809: "Pseuopriacanthus 749" (comment in the file).
- PDF 809: "Pteropods of 258, 570" (comment in the file).
- PDF 807: "Mechanism 5, 161, 185, etc": no full stop after "etc" (comment in the file).
- PDF 804: "Fidler, Prof. T. Claxton 691, 674, 696": the pages are out of order. 691 may be a misprint, but it is kept as printed.
- PDF 807: "Mathematics 719, 778 etc.": no comma before "etc.", unlike every other entry. Kept as printed.

## Faint or broken marks, kept at their sensible reading (they do not change the sense)

- A speck over a comma makes it look like a semicolon: "Batsch, A. J. G. K." (PDF 801), "Cook, Sir T. A." (PDF 802), "Worthington, A. M. 235, 254" (PDF 813). Transcribed as commas, with a comment in the file each time.
- A speck on the baseline after a word, read as nothing: "Errera, Leo 8" (PDF 804) and "Riccia 372" (PDF 810), each with a comment. There are also specks before page numbers with no comment: "Bamboo, growth of 77", "Bateson, W. 104", "Bisection of solids 352" (OCR ":"), all on PDF 801; "De Candolle … A. P. 20", "Dürer, A. … 742", both on PDF 803; "Emarginula 556" (PDF 804); "Lesage, G. L. 18", "Wolff's 3, 51" (PDF 807); "Nostoc 300" (PDF 808); "Thurammina 256" (PDF 812).
- "Brücke, C." and "Bowman, J. H." (PDF 801) look like full stops at 300 dpi. At 600 dpi they are commas.
- "Cyathophyllum" (PDF 803): the u of "-phyllum" is damaged.
- Commas that are printed and kept even though they are odd: "Addison, Joseph, 671", "Bone, 425", "Crane-head, 682", "Crayfish, sperm-cells of, 273", "Degree, differences of, 586", "Dromia, 275", "Eel, growth of, 85", "Hop, … stem of, 627", "Logarithmic spiral, 493".
- Spacing that is typography only was normalised: "Davenport,C. B." (PDF 803), "Hexagonalsymmetry" (PDF 805), "J.C. F." (Wolff, PDF 813) and "Plato 2,478,720" (PDF 809) are written with ordinary spaces.

## Judgments for the reviewer

- Index entries such as "Garden of Cyrus", "Bacillus … B. ramosus", "Nautilus … N. umbilicatus", "Sectio aurea", "Biogenetisches Grundgesetz" and "orientirte" are printed in roman type on these pages (checked on zooms). So no `<em>` or `<pubtitle>` was added.
- Page ranges "570–575", "571–577", "98–103" and "613–624" are written with `<ndash/>`. "Russow, — 73, 75" (PDF 810) uses `<mdash/>`.
- The imprint is included as a paragraph. The survey records it as part of p. 793. A reviewer may prefer to drop it.
- The letter groups have no headings because the original prints none. If the book wants letter headings for navigation, that would be an addition to the original.

## Renumbered divisions

None.

## Conventions to add

- A printed index is transcribed as one `ul cols="2" marker=""` for each letter group, inside a `p`, with page numbers as plain text (not linked).
- A speck that makes a comma look like a semicolon in a list of names and pages is read as a comma, with a comment.
