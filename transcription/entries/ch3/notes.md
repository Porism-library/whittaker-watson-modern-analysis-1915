# Notes: Chapter III, Continuous functions and uniform convergence

Printed pages 41-60, PDF 53-72. The chapter fills its pages alone: it opens at the head of PDF 53
and ends with Miscellaneous Example 9 at the foot of PDF 72.

## What was done

- Pass 1: the OCR of PDF 53-72 read beside every page image; manifest in `manifest.md`.
- Pass 2: the whole chapter written into `source/entries/ch3.ptx`. The prose comes from the OCR,
  checked line by line against the page images. All mathematics was read from zooms (250-600 dpi).
  Every relation sign was checked on a zoom (⩽ / < / ⩾ / ≠).
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count, checked page by page against the scan (the file has the same number):
  53:4, 54:2, 55:3, 56:4, 57:4, 58:8, 59:4, 60:5, 61:5, 62:8, 63:6, 64:5 (plus the footnote formula,
  set inline), 65:2, 66:1, 67:6, 68:4, 69:4, 70:7, 71:4, 72:4.
- 22 sections, 3 theorems, 6 corollaries, 16 examples inside sections, 9 Miscellaneous Examples,
  6 references, 30 footnotes.

## Structure and markup choices (for the reviewer)

- **Renumbered divisions.** All Peano sections (3·1, 3·2, 3·21, 3·22, 3·3, 3·31, 3·32, 3·33,
  3·34, 3·341, 3·35, 3·4, 3·5, 3·6, 3·61, 3·62, 3·63, 3·64, 3·7, 3·71, 3·72, 3·73) are flat
  `section`s, as in ch12. PreTeXt numbers them 3.1-3.22 in order:

  | printed | PreTeXt | xml:id |
  |---|---|---|
  | § 3·1 | 3.1 | ch3-section-dependence |
  | § 3·2 | 3.2 | ch3-section-continuity-real |
  | § 3·21 | 3.3 | ch3-section-simple-curves |
  | § 3·22 | 3.4 | ch3-section-continuity-complex |
  | § 3·3 | 3.5 | ch3-section-uniform-convergence |
  | § 3·31 | 3.6 | ch3-section-condition-uniformity |
  | § 3·32 | 3.7 | ch3-section-discontinuity |
  | § 3·33 | 3.8 | ch3-section-absolute-uniform |
  | § 3·34 | 3.9 | ch3-section-weierstrass-test |
  | § 3·341 | 3.10 | ch3-section-infinite-products |
  | § 3·35 | 3.11 | ch3-section-hardy-tests |
  | § 3·4 | 3.12 | ch3-section-double-series |
  | § 3·5 | 3.13 | ch3-section-concept-uniformity |
  | § 3·6 | 3.14 | ch3-section-heine-borel |
  | § 3·61 | 3.15 | ch3-section-uniform-continuity |
  | § 3·62 | 3.16 | ch3-section-upper-bound |
  | § 3·63 | 3.17 | ch3-section-intermediate-values |
  | § 3·64 | 3.18 | ch3-section-fluctuation |
  | § 3·7 | 3.19 | ch3-section-power-series |
  | § 3·71 | 3.20 | ch3-section-abel-continuity |
  | § 3·72 | 3.21 | ch3-section-abel-multiplication |
  | § 3·73 | 3.22 | ch3-section-vanishing-power-series |

  Every reference inside the chapter is an `xref` with the printed label as custom text. Other entries
  already cite these sections with `<!-- XREF: ch3, § 3·xx -->` comments (appendix, ch10, ch11, ch14,
  ch16, ch17). These ids are their targets.
- Theorem blocks: the italic statements of § 3·6 (PDF 65), § 3·72 (PDF 70) and § 3·73 (PDF 70) are
  `theorem`s. The italic statement of § 3·32 (PDF 59) is the end of the sentence "We shall now shew
  that ...", so it stays `em` in the paragraph. The "two theorems" (I), (II) of § 3·21 (PDF 56) are
  assumed, not proved, and are printed in roman as ordinary numbered paragraphs, so they stay paragraphs
  like (i), (ii) on PDF 55. A reviewer may want them as `theorem`s (or an `axiom` class).
- Corollaries (i), (ii) of § 3·61, (i), (ii) of § 3·62 and 1, 2 of § 3·73 are `corollary` blocks.
  The bracketed proof of § 3·61 Corollary (ii) ("[Let n be ...]") follows as plain paragraphs, because
  no "Proof" is printed.
- The list (i)-(iii) in the proof of § 3·6 (PDF 66) is set as a list with hanging indents, so it is an
  `ol` with marker "(i)". Its items have ids, and "condition (i) above" and "(iii) above" are xrefs to them.
- References to examples: "§ 3·2, example" (PDF 68) points to the first example of § 3·2 (the
  sum/product/quotient of continuous functions); "§ 3·2 example" in § 3·64 Example 3 (PDF 69) points
  to the second (monotonic functions, limits f(x ± 0)). This is decided by the sense.
- Footnote marks on headings (§§ 3·31, 3·34, 3·341, 3·35, 3·64, 3·71, 3·72) hang on the first words
  of the section, each with a comment (conventions.md).
- The footnote formula for K^{2/α} (PDF 64) is a display in the print. A footnote holds no display, so
  it is set inline with a comment, as ch12 did.
- "[Note. ...]" in § 3·31 Example 2 (PDF 58): "Note" is in small capitals. It is kept as text in its
  bracket inside the example, because a `note` element cannot sit inside an `example`.
- Σ′ with limits (S_{p,q}, PDF 64) is written `\sideset{}{'}\sum`. Plain Σ′ is `\sum{}'`.

## Conventions to add

- **Small capitals for emphasis** in running text (INDEPENDENT, CONVERGE UNIFORMLY, ALL, INDEPENDENT OF;
  PDF 57, 61) are marked `<alert>`, which keeps them apart from italic `em`.
- **κ**: on PDF 67 (§ 3·61 Corollary (ii)) the bound is an x-height letter with no ascender. By the
  k / κ rule it is κ, so `\kappa`.
- **Σ′ with limits**: `\sideset{}{'}\sum_{...}^{...}`.

## Questions that change the mathematics

1. **a / α in § 3·4, PDF 63.** In the text the exponent is the heavier α ("let α be positive",
   "if α > 2"), and so it is in |mω₁ + nω₂|^α and every exponent ½α. In two places the exponent
   looks like a light Latin *a* at 600 dpi: the series Σ 1/(z + 2mω₁ + 2nω₂)^a in the text, and both
   sides of the inequality with C. These are transcribed as `a`, with a comment at the head of § 3·4.
   The mathematics needs one quantity throughout, so these are almost certainly α in a different
   fount. A person should decide whether to write `\alpha` in all three places.
2. **Footnote to § 3·71, PDF 69: "In the case when Σ aₙ converges, the theorem is obvious from § 3·7."**
   At 600 dpi there are no modulus bars, but there are wide gaps on each side of aₙ. The sense, through
   § 3·7 (absolute convergence at z = 1), needs Σ|aₙ|. It is transcribed as printed (Σ aₙ), with a
   comment.

## What looks wrong in the original (kept as printed)

- PDF 59, § 3·32: the first line of the chain is printed "|f(z) − f(z′)| = |{Sₙ(z) − Sₙ(z′)}| + |Rₙ(z) − Rₙ(z′)|".
  The argument gives ⩽, not =, and the bars as printed enclose each brace on its own. Kept, with a
  comment.
- PDF 57, § 3·3: "uniformity of convergence *near* a point z" is defined with the circle |z − z₁| ⩽ δ
  (z₁ for z). Kept.
- PDF 62, § 3·35: "Example. 2." has a full stop after "Example". Kept in the Original comment.
- PDF 66, § 3·6, small type: "the interval J(Pₙ)", where the theorem uses J_r and P_r. Kept.
- PDF 67, § 3·61 Cor. (ii): "numbers x₁, x₂, … xₙ" where the chain that follows ends at x_{r−1}, and
  "½rε" followed by "½nε". Kept.
- PDF 68, § 3·62 Corollary (ii) ends "attains its upper bound" with no full stop. Kept, with a comment.
- PDF 70, § 3·73: "|aₘ| − |s| > ½|aₘ|" is printed with a strict >. Kept.

## Broken type kept at its sensible reading (no question)

- PDF 57, § 3·3: "set ot values": a broken f. Written "of", with a comment.
- PDF 57, footnote *: "invest gation": the i did not print. Written "investigation", with a comment.
- PDF 57, § 3·31: the closing bar of |R_{N,p}(z)| is a short broken stroke. Kept, with a comment.
- PDF 61, § 3·341: the closing modulus bar of the product display did not print. It is supplied,
  since the opening bar requires it, with a comment.

## Other readings a reviewer may check

- PDF 65, § 3·5 (small type): the subscripts in η_z, ζ_z (OCR "η,") are read as the small-type italic z,
  since the number depends on the point z. The same subscript is in "(ζ_z)" on PDF 64.
- PDF 72, Misc. Ex. 9: cos(nθ + α) has the squat small-type α; "a cosec ½θ, where a = lim uₙ" has
  Latin a (conventions.md, a / α). They are different quantities.
- PDF 55: "let f(x) = sin π/(2x)" is printed inside a line of text, so it is inline. PDF 69 "Then, if
  |z| ⩽ |z₀|, |aₙzⁿ| ⩽ |aₙz₀ⁿ|." and PDF 72 Misc. Ex. 7 set the formula apart on the text line, so they
  are displays. PDF 69: Abel's lim (Σ aₙxⁿ) = Σ aₙ stands alone on a line, flush left, so it is a display.
- PDF 58, § 3·31: "as in § 2·22 (I)": printed with a capital I in parentheses. Kept.
- PDF 58, Example 1: the first denominator is printed "1 (x+1)", written `1\,(x+1)`.

## References to other entries (XREF comments)

ch2: §§ 2·2 (and "examples 1 and 2", "example 2"), 2·22, 2·31, 2·301 (and "corollary"), 2·33, 2·34,
2·5 corollary, 2·53, 2·6, 2·7. ch5: § 5·13. ch8: § 8·43. The Appendix (PDF 55, footnote †) is an
`xref` to `appendix`.
