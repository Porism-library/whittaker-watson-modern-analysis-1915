# Notes: ch7, Chapter VII, The expansion of functions in infinite series

PDF 137–161, printed pages 125–149. File: `source/entries/ch7.ptx`.

## What was done

- I read the skill, `scans.md`, `pitfalls.md`, `identifiers.md` and `block-classes.md`, the
  conventions file, and the finished ch4 entry and its review. The markup follows ch4:
  - every printed section is a flat `section`;
  - examples are `example`, the Miscellaneous Examples are `exercises`;
  - the References are raw `biblio`;
  - the Note is a `note`, and footnotes on headings hang on the first words of the section.
- I took the prose from `./scan pagetext` and checked it against the page images. I read all
  the mathematics from about 95 zooms (`zoom/p137a` … `p161c`), at 600 dpi wherever a sign, a
  letter or a bar was in doubt.
- I cropped the one figure (Borel's polygon, PDF 153) as `assets/ch7-figure-1` and checked the
  crop box on a zoom (`p153fig`). It is unnumbered and has no caption: an empty `caption`, as the
  conventions say.
- `./scan validate`: clean, and every reference has its target. I added no macros.
- **Footnotes:** 29 on the pages; in the file, 28 `fn` and the Bromwich footnote. That one is
  a `note` inside its `biblio`, because PreTeXt allows no `fn` there. The ‡ mark printed twice
  on PDF 150 is explained below.
- **Displays** (`md`) on each page, counted in the file between the page comments and checked
  against the page: 137: 3, 138: 7, 139: 10, 140: 5, 141: 8, 142: 9, 143: 6, 144: 9, 145: 11,
  146: 5, 147: 10, 148: 6, 149: 6, 150: 6, 151: 5, 152: 6, 153: 3, 154: 4, 155: 5, 156: 8,
  157: 10, 158: 11, 159: 13, 160: 13, 161: 10; 189 in all. A display of several lines (one
  `md` with `mrow`s) counts once. Two kinds of formula are inline, as in ch4:
  - a formula on the same line as "Example N." (§ 7·4 Examples 4–8, PDF 148);
  - formulas that run in the line of text (the roots in § 7·32 Ex. 1; the general term in
    Misc. Ex. 13).
- **Small type** is marked by comments: all of § 7·81; the paragraphs after the main result
  of § 7·4; the Carda remark (PDF 138); "Integrating by parts" (PDF 144); the "summable (B)"
  paragraph (PDF 153); the Note and the Corollary of § 7·6.

## Renumbered divisions

The printed sections are flat PreTeXt sections, numbered in sequence. Every reference to one
of them in this entry is an `xref` with `text="custom"` and the printed label.

| printed | PreTeXt | xml:id |
|---|---|---|
| § 7·1 | 7.1 | ch7-section-darboux |
| § 7·2 | 7.2 | ch7-section-bernoullian |
| § 7·21 | 7.3 | ch7-section-euler-maclaurin |
| § 7·3 | 7.4 | ch7-section-burmann |
| § 7·31 | 7.5 | ch7-section-teixeira |
| § 7·32 | 7.6 | ch7-section-lagrange |
| § 7·4 | 7.7 | ch7-section-rational-fractions |
| § 7·5 | 7.8 | ch7-section-infinite-products |
| § 7·6 | 7.9 | ch7-section-weierstrass-factor |
| § 7·7 | 7.10 | ch7-section-cotangents |
| § 7·8 | 7.11 | ch7-section-borel-integral |
| § 7·81 | 7.12 | ch7-section-borel-continuation |
| § 7·82 | 7.13 | ch7-section-inverse-factorials |

Targets other entries may cite:
- equation (1) of § 7·2: `ch7-eq-1`;
- Burmann's theorem: `ch7-theorem-burmann`;
- Lagrange's theorem: `ch7-theorem-lagrange`;
- Borel's integral: `ch7-theorem-borel`;
- the § 7·6 corollary: `ch7-corollary-weierstrass`.

## References to other entries

- Links made (the targets exist): §§ 2·21, 2·36, 2·71 (ch2); §§ 3·34, 3·73 (ch3); §§ 4·3, 4·43
  (ii), 4·44 and its corollary, 4·5, 4·62, 4·7 (ch4).
  - "§ 4·43 (ii)" links to the section, since ch4's (II) has no id of its own.
- Left as XREF comments (ch5, ch6 and ch8 are not transcribed yet):
  - ch5: §§ 5·22, 5·23, 5·32, 5·4, 5·5, 5·5 example, 5·64;
  - ch6: §§ 6·1, 6·3, 6·31;
  - ch8: § 8·41.
- The page reference "example 2 (p. 122) of Chapter vi" (PDF 138) is ch6's Miscellaneous
  Example 2 on PDF 134. I left it as an XREF comment naming the page.

## Open questions for a reviewer (these change the mathematics)

1. **PDF 140, § 7·21 Example 1: "where φ_κ(t) is the Bernoullian polynomial of order n".**
   - The subscript is an x-height letter shaped like κ (zoom p140h).
   - I kept κ as printed, with a comment.
   - If a reviewer reads it as a worn italic n, change it to `\phi_n`.
2. **PDF 145, § 7·32 Example 1: "|α| < ½|a|".**
   - The denominator of the small fraction is curved like a 2 (zoom p145c). The ¼ of
     Example 2 on the same page has a clear 4 (p145d). So I read ½.
   - It is small and heavily inked; please check.
3. **PDF 145, § 7·32 Example 1: α and a.**
   - The parameter is the heavy, squat small-type α (in |α|, α/z, 4α, α^n). The point is the
     thin Latin a with a stem (zooms p145a, b, e, f, g).
   - I wrote them so, following the shapes.
4. **PDF 160, Misc. Ex. 21: α_g in the formula, but "a_g = k sin …" in the definition.**
   - The exponents e^{−α_g} are the heavy α beside β_g (p160d). The defined letter is the thin
     Latin a (p160e).
   - Kept as printed: a printer's inconsistency, like ch4's Misc. Ex. 2.
5. **PDF 160, Misc. Ex. 18: ν.**
   - It is pointed at the foot, with no curl at the top right, unlike the Latin v of
     "−π < v < π" on PDF 154 (p160nu, p154v). So I wrote ν.
   - A short faint mark after the first Σ (p160g) I took for a speck, not a prime. The text
     says separately that the terms m = n are omitted.

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- **PDF 148, § 7·4 Example 3.**
  - The integrand's first factor is printed (π⁴z² − ¼x⁴) (p148c). The function on p. 135 has
    (π⁴z⁴ + ¼x⁴).
  - The sum there has (−1)^r where p. 135 has (−)^r.
- **PDF 140, § 7·21 Example 1.** The remainder's denominator is printed "2n !", with no
  brackets (p140f).
- **PDF 150, § 7·6.**
  - "a_n | → ∞": the opening bar is not printed (p150e, p150f).
  - In the "Then" display the left-hand side has no modulus bars (p150b).
- **PDF 155, § 7·82.**
  - "the circle | ξ = 1": the closing bar is not printed (p155a).
  - "and so F(ξ) < M₁|(1 − ξ)^{−r}|" has no bars on F(ξ).
  - "b_n = … = F^n(0)" has no brackets on n.
  - The bracket "{ξ + n/(n+1) ξ}" is as printed (p155c).
- **PDF 140.** The second and third Euler-Maclaurin displays have (−)^m B_m, where the first
  has (−)^{m−1} B_m. As printed.
- **PDF 142.** In Burmann's theorem R_n has φ(z) and dz inside the z-integral. As printed.
- **PDF 152.** "lim_{t→∞} e^{−t}φ^{(m)}(t) = 0" has (t), not (zt). As printed.
- **PDF 157, Misc. Ex. 4** begins "By taking φ(x + 1) = …". As printed.
- **PDF 158, Misc. Ex. 9** defines S^{(m)}_{2n+1} but uses S^{(1)}_{2(n+1)}. As printed.
- **PDF 154.** "Annales de l'Ecole" has no accent; PDF 159 prints "l'École". As printed.

## Marks read at their sensible reading (not questions)

- One-barred "=" in the small type, read as "=":
  - the lower limits "n−1" of the sums on PDF 137 (§ 7·1 Example, p137f), PDF 142 (§ 7·3
    Ex. 1, p142c) and PDF 156 (Misc. Ex. 2, p156c);
  - the subscript "z−a" on PDF 142 (p142d).
  The same faint "=" shows in "z=a" beside a clear "t=0" on PDF 142.
- PDF 137: a speck over the minus inside the braces of Darboux's formula (p137b).
- PDF 144: the f′ of A_n in § 7·32 has a speck beside the prime; it is a single prime
  (p144g). The mathematics agrees.
- PDF 160: the o of "Bologna Memorie" carries a blot (p160h).
- PDF 150: "disposal ;‡since" has a speck after the semicolon; it is not a mark.

## Judgments

- **Doubled ‡ on PDF 150.** The mark ‡ is printed after "converges for all" and again after
  "do not affect its convergence"; the page has one footnote ‡ ("Provided that z is not at one
  of the points a_n for which m_n is negative"). I attached it to "for all ‡ finite values of
  z", whose words it qualifies, and recorded the second mark in a comment.
- **Theorem blocks.** These are the italic statements set without a heading. They are not
  the Teixeira hypotheses, which are roman.
  - Burmann's theorem, Lagrange's theorem and "Consequently when |z| < r …" are `theorem`s.
  - The italic statement of § 7·81 ("Then Borel's integral represents … polygon.") is also a
    `theorem`. Its parenthesis is roman in the print; a comment says so.
- **"Note."** As in ch4, the word "Note" (small capitals) is left to PreTeXt's heading, and
  the brackets are kept.
- **Corollary of § 7·6** is a `corollary`.
- **Displays with a lead word** ("where", "and", "Then", "Hence", "Since") set in the left
  margin on the formula's line: the word is text before the `md`.
- **Equation (1)** has a dotted leader and a full stop after the label. It is `\tag{1}`, as
  ch11 does; the leader and the stop are left out.
- **Determinant of Misc. Ex. 15.** Its dotted rows are set with `\cdots` in each column,
  since MathJax has no `\multicolumn`.

## Conventions to add

- Σ′ with limits (a sum with one term left out, § 7·7 Example 1):
  `\sideset{}{'}\sum_{r=1}^{n}`. The conventions' `\sum{}^{\prime}` cannot take an upper limit.
- A product printed with a low point (2.4, 1.3.5 … (2m−1), r^n . n!): `\cdot`.
- A footnote on a name in the References: PreTeXt allows no `fn` in a `biblio`. Its text is
  a `note` (with a `p`) at the end of the entry, with a comment.
- Chapter numbers cited in the text ("Chapter vi") are written as ch4 writes them: an `xref`
  with the capital numeral as its custom text.
