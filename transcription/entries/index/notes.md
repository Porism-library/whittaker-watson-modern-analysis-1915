# Notes: General index (entry `index`)

PDF 557–572, printed pp. 545–560. File: `source/entries/index.ptx`. `./scan validate`: clean,
every reference has its target.

## What was done

- Pass 1: looked over the page layout (PDF 557, 558, 572) and wrote `manifest.md`.
- Pass 2: took each page's OCR text (`./scan pagetext`) and read every line against zooms at
  about 250 dpi, four strips per page, with 600-dpi zooms where a digit or symbol was in doubt.
  Bold headwords, italic page numbers, italic "see"/"See also" and every formula were read from
  the zooms. The OCR's page numbers were corrected wherever the zoom showed something else
  (e.g. PDF 559 "Constants e1, e2, e3, 436" where OCR had 486; PDF 560 "Curve, simple, 43"
  where OCR had 48; PDF 565 "Mehler-Dirichlet integral for, 308" where OCR had 208; PDF 566
  Weber's "*203*" where OCR had 263).
- Pass 3: `./scan validate` is clean.

## Markup choices (for a reviewer to check)

- **Structure.** One `p` > `ul marker=""` for each letter group (the print separates letters
  only by a blank line and prints no letter headings); each entry is an `li`. A comment
  `<!-- A -->` etc. marks each group. The hanging indent of the print is the list's.
- **Bold.** The bold headword is `<term>`, as is every bold cross-reference heading after
  "see"/"See also". Where a bold part comes later in the entry ("Zeta-function, ζ(s), ζ(s, a),
  **(of Riemann)**"; "**Limits, greatest of** and **least of**") each bold run is its own `term`.
  Where a bold word is followed by plain text in the same word ("**Cosine**-integral",
  "**Sine**-integral", "**Error**-function"), only the bold part is in the `term`.
  On the darker-printed pages (PDF 559, 563) the boundary between bold and roman was judged
  with care but is less certain; e.g. "**Chartier's** test …", "**Hardy's** convergence
  theorem …" (PDF 559, 563) were taken as bold for the name only, as in the parallel
  "**Bertrand's** test …".
- **Italic page numbers** (the preamble's theorems in examples) are `<em>`. Italic "see",
  "See also", "and", "et seq.", "qua", and the italic phrases "see also under the names of
  special functions" etc. are `<em>`.
- **Page numbers are plain text, not links.** Rule 4 asks for page references to be `xref`s
  to their targets. An index is several thousand page references, nearly all into other
  entries whose files are separate jobs; marking each with an `<!-- XREF -->` comment was not
  practicable and would not be what the reader of an index needs. They are kept as printed
  text. A reviewer may prefer PreTeXt's native `idx` mechanism later; that is a book-level
  decision.
- **Chapter references** "(Chapter v)" etc. are `Chapter <xref ref="ch5" text="custom">v</xref>`,
  the form the other entries use; "(Appendix)" on PDF 561 links to `appendix`; "Chapters
  xx–xxii" links both ends. The small-capital Roman numerals are lower case.
- **Single quotes** round 'summing' are `<sq>`. Ranges use `<ndash/>`. "special types of
  equations :—Bessel's" (PDF 566) is `:<mdash/>`.
- **The printer's imprint** at the foot of PDF 572 is kept as a final `p` in ordinary case
  (it is small capitals), with a comment. Drop it if the book's conventions treat it as
  furniture.
- **Line-end hyphens** were removed ("hyper-/geometric", "co-/efficients" → "coefficients",
  the spelling the index uses elsewhere). Hyphens kept where printed mid-line
  ("Theta-functions", "Heine-Borel", "Mellin-Barnes", "mean-value", etc.).

## Could not settle

- **PDF 565, "Lacunary function, 48".** A reader has written a "9" in ink over the first digit
  of the page number. The printed digit beneath can't be read. The OCR's "48" is kept, with an
  `UNREADABLE` comment. The reader's correction would give 98. (The reviewer should decide
  whether the printed text can be recovered from another copy.)
- **PDF 559, "Circular functions … relation with Gamma-functions, 233".** The last digit is a
  little blurred (OCR: 238). Read as 3, matching "Gamma-function … circular functions and,
  233" on PDF 562.
- **Gegenbauer's C_n^ν (PDF 562, 565).** The superscript was read as Greek ν by its shape at
  600 dpi (round left stroke). The conventions file says ν occurs only in Chapter XVII
  examples, so a reviewer should confirm this against Chapter XV's Gegenbauer function.

## Looks wrong in the original (kept as printed)

- PDF 559: "Confluent hypergeometric function … 331–348 (Chapter xv)" where the chapter is XVI.
  Checked at 600 dpi: the page prints "xv)". The printed text is kept, the link goes to `ch16`,
  and a comment says so.
- PDF 565: Jacobian elliptic functions, "517, *520*, 520, *526*": 520 printed twice.
- PDF 568: Recurrence formulae, "353, *366*, 366, *367*": 366 printed twice.

## Faint or heavy marks (kept at the sensible reading)

- PDF 557: "for *E*(*u*), 511, *527*": the 511 looks heavier than its neighbours, like bold.
  Kept roman, since there is no bold page-number convention.
- PDF 559, 560, 562, 565: the article "a" in "continuous function of a", "interior of a",
  "expansions of a function", "expansion of a function" prints heavy, like bold. Kept roman.
- PDF 564: "Liouville-Neumann method" looks a little heavier. Kept roman.
- PDF 567: "Abel's theorem": a speck over the second e makes it look accented. Written
  "theorem", with a comment.
- PDF 568: "Period-parallelogram, 423": a speck makes the comma look like a semicolon. Written
  as a comma, with a comment.
- Stray specks after "Even functions … 400 ·" (PDF 561), "Uniformisation, 447 ." (PDF 571),
  "of Mathieu,· [se_n…]" (PDF 567) and "at infinity, 104; simple" (PDF 572) were dropped or
  read as the punctuation they stand for.

## Renumbered divisions

None.

## Conventions to add

- Bold index headwords → `term`; italic page numbers → `em`; letter groups → `p`/`ul marker=""`
  with `li` per entry (the index's layout, if any other index or list in the book needs it).
- Upright operator-letters: Jacobi's Zeta-function Z(u) → `\mathrm{Z}(u)`; the Eta-function
  H(u) → `\mathrm{H}(u)`; Ci, Si, Ei, Li, Erf, Erfc → `\mathrm{…}`; am → `\operatorname{am}`.
