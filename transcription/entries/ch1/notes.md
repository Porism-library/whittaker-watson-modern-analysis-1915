# Notes: Chapter I, Complex numbers (ch1)

Printed pages 3-10, PDF 15-22. The chapter runs from the heading "CHAPTER I" (PDF 15) to
"(Math. Trip. 1895.)" at the foot of PDF 22; Chapter II begins on PDF 23.

## What was done
- Pass 1: read the OCR (`./scan pagetext 15 22`) and every close-up; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/ch1.ptx`: prose from the OCR checked line by line against the
  close-ups, mathematics from the close-ups and zooms. Page comments at each printed page.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No macros were added to `main.ptx`. No figures.

## Glyph checks (which line settled each page)
- **a / α**
  - PDF 17: "Let α, β, … be real numbers" and "(written α + β)" are α (open bowl, crossed tail,
    no stem; zooms `p17alpha`, `p17alpha-tight`).
  - **PDF 18 (small type): "is called the sum a+β", "The difference a−β", "real numbers a, β".**
    At 1200 dpi (`p18suma-tight`) the letter has a closed bowl and an upright right stem. That is
    the same shape as the a of "(a+b)" on the same page (`p18ab-tight`), not the α of PDF 17.
    Transcribed as **Latin a**, as printed, with a comment. The sense requires α. **Reviewer: please
    confirm.** (The letter is heavier than the italic a of "a₁" on the same page, `p18a1-tight`.
    It may be a wrong-font sort.)
  - The a₁, a₂ of the proof on PDF 18 (`p18a1-tight`, `p18c2c1`) are Latin a.
  - PDF 19: the a, b, c are Latin (`p19abc3`). PDF 22: the a, b, c, … k of Example 3 are Latin
    (`p22abc`).
- **Relation signs**
  - PDF 18: "y > x" (`p18yx`) and "< ½(y−x)" (`p18c2c1`) are plain > and <. In "c₂+d₂ ⩾ y,
    c₁+d₁ ⩽ x, … ⩾ y−x" (`p18ineq`) the signs have a single slanted bar: `\geqslant`, `\leqslant`.
  - PDF 17: "A₁+B₁ < A₂+B₂" (`p17ab`) and "0 < p−q < q" (`p17fn`) are plain <.
  - PDF 20: "|x+iy| + |u+iv| ⩾ |…|" has a single slanted bar (`p20geq`): `\geqslant`.
  - PDF 21: "−π < arg z ≦ π" has an upright double bar: `\leqq`. This is the conventions' own
    sample line.
- **μ** on PDF 22 (`p22mu`): Greek mu, with its descender. **k** on PDF 22 is Latin k, in the
  sequence a, b, c, … k. The conventions leave k / κ unsettled, but this k is plainly Latin.

## What looks wrong in the original (kept as printed)
- PDF 18: "belonging neither to (A + B) nor to (a + b)". The proof is about the classes
  (A₁+B₁) and (A₂+B₂). Zoomed (`p18neither`): this is what the page prints.
- PDF 18: "a + β", "a − β", "a, β" with Latin a (see above).
- PDF 22: in the display "z₁ = r₁(…)," / "z₂ = r₂(…)" the second line has no comma. Kept.

## Faint marks (sensible reading kept, no question)
- PDF 18, § 1·3: a speck before "sum" ("the ˈsum of two displacements"). Ignored.
- PDF 19: a speck after "zero," ("zero,-then"). Ignored.
- PDF 21: a speck after "point P." Ignored.

## Judgments for the reviewer
1. **Small type.** Passages set in small type are plain `p` elements, each preceded by
   `<!-- Small type in the original -->` (or a comment giving where the small type ends). They
   are on PDF 15-16 (Maseres and Frend), PDF 16 (√2), PDF 17-18 (the proof of the sum, through
   "commutative laws."), PDF 19-20 (the circular functions and quaternions), and PDF 21 ("From
   geometrical considerations …").
2. **References list.** A `references` division may hold only `biblio` elements (validation
   rejects a `p`). So the three italic subject headings ("The logical foundations of the theory
   of number.", "On irrational numbers.", "On complex numbers.") are raw `biblio` elements of
   their own, in the printed order, with a comment saying so. PreTeXt will give them numbers like
   the real entries. Names printed in small capitals are in ordinary case. Roman numerals printed
   in small capitals ("Ch. I", "II", "Ch. III", "Appendix I") are in ordinary capitals.
3. **Miscellaneous Examples** is an `exercises` division with three `exercise`s. The credit
   "(Math. Trip. 1895.)", printed flush right at the end of Example 3, is a last paragraph of that
   exercise's statement.
4. **Footnote on a heading.** The * on "Dedekind's" in the heading of § 1·2 (PDF 16) hangs on
   "The geometrical property", the first words of the section, with a comment.
5. **Inline formulas kept inline.** The three fractions for y on PDF 17 and the fractions of
   Example 3 on PDF 22 are set inside the text line in the original. They are `<m>` with `\dfrac`
   (not displays).
6. **Displays with "and" / "or" at the left margin** (PDF 19: [x,0]… and [0,y]…; PDF 20: {…}^½
   or {…}^½) are two `md` elements with the word between them in the paragraph.
7. **"We write θ = arg z"** (PDF 21): the formula is set off, centred on its own line. Made a
   display.
8. **Σ cos pθ** (PDF 22): a text-size capital sigma used as a summation. Written `\sum`.
9. **Date ranges and the like** ("1731—1824", "§§ 1—12", "1798–9") are printed with a long dash
   or an en dash. Written `<ndash/>` throughout.
10. **"ab . c = a . bc"** (PDF 19): the dots are written `\,.\,`.
11. **Fractional exponent ½** (PDF 20, 21): written `^{\frac{1}{2}}`.

## Conventions to add
- **Small type:** plain paragraphs marked with the comment `<!-- Small type in the original -->`.
- **Decimal point inside a number in mathematics** (√2 = 1·414213…, PDF 16): written
  `1{\cdot}414213\ldots`. The conventions fix only the point in section numbers.
- **Range dashes** in dates and section ranges: `<ndash/>`.
- **Subject headings inside a chapter's reference list:** raw `biblio` elements (see judgment 2).

## Renumbered divisions
None. Sections 1·1-1·5 are numbered 1.1-1.5 by PreTeXt. References and Miscellaneous Examples
are unnumbered in the original. PreTeXt may give the `exercises` division a number of its own.

## References to other entries
- PDF 21, footnote ‡: "See the Appendix" is an `xref` to `appendix`.
- PDF 15, footnote §: "§ 1·3" is an `xref` to `ch1-section-complex-numbers`.
