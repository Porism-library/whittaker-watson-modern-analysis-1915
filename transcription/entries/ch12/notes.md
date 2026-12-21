# Notes: Chapter XII, The Gamma function (ch12)

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md), conventions.md, the glyph reference,
  and ch10/ch11 as models of the book's markup.
- Pass 1: manifest in `manifest.md`.
- Pass 2: the whole chapter, PDF 241–270 (printed 229–258), from the chapter heading to
  the end of Miscellaneous Example 50, in `source/entries/ch12.ptx`. Prose from the OCR
  checked against the close-ups; all mathematics read from the close-ups, with 600-dpi
  zooms (in `zoom/`) for relation signs, a/α, ζ/ξ and worn places. Page comments
  `<!-- page N (PDF M) -->` at each printed page.
- Two figures cropped: `assets/ch12-figure-1` (Hankel's contour, PDF 251) and
  `assets/ch12-figure-2` (Pochhammer's contour, PDF 263). Neither has a label or caption
  in the original, so each `figure` has an empty `caption`.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No macros added to `main.ptx`.

## Structure and markup choices

- Each § 12·x is a `section`. Examples inside sections are `example`. The Miscellaneous
  Examples are `exercise` in `exercises`, as in ch10. The corollaries of §§ 12·14 and
  12·15 are `corollary`.
- Small type is marked with `<!-- Small type in the original ... -->` comments, as ch10
  and ch11 do. Wholly small: §§ 12·16, 12·21, and all examples. Partly small: the proof
  of the inequalities in § 12·2; the formula for γ and the bound for K in § 12·3; the
  evaluation of I and J in § 12·31; the tables and minimum paragraph in § 12·33.
- Footnotes on headings (§ 12·15 Gauss, § 12·3, § 12·43 Pochhammer, § 12·5): hung on the
  section's first words, with a comment, as conventions.md says.
- The footnote on Nielsen's entry in the References (PDF 265): a `biblio` may not hold an
  `fn`, so its text is the biblio's `note`, with a comment. **Reviewer: check.**
- Footnote ‖ on PDF 242 contains a displayed formula. An `fn` cannot hold `md`, so the
  formula is set inline with `\displaystyle`, with a comment.
- Attributions in parentheses at the end of examples, such as "(Euler.)" and
  "(Trinity, 1897.)", are kept as text at the end of the example's paragraph.
- References to other chapters' sections are written as printed, with
  `<!-- XREF: chN, § ... -->`. "Chapter xiii" (PDF 259) is an `xref` to `ch13`.
  "example 7 of Chapter vii (p. 145)" (PDF 256) is printed text with an XREF comment.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| § 12·1 | 12.1 | ch12-section-weierstrassian-product |
| § 12·11 | 12.2 | ch12-section-euler-formula |
| § 12·12 | 12.3 | ch12-section-difference-equation |
| § 12·13 | 12.4 | ch12-section-infinite-products |
| § 12·14 | 12.5 | ch12-section-circular-functions |
| § 12·15 | 12.6 | ch12-section-multiplication-theorem |
| § 12·16 | 12.7 | ch12-section-logarithmic-derivates |
| § 12·2 | 12.8 | ch12-section-euler-integral |
| § 12·21 | 12.9 | ch12-section-negative-argument |
| § 12·22 | 12.10 | ch12-section-hankel |
| § 12·3 | 12.11 | ch12-section-gauss-integral |
| § 12·31 | 12.12 | ch12-section-binet-first |
| § 12·32 | 12.13 | ch12-section-binet-second |
| § 12·33 | 12.14 | ch12-section-stirling |
| § 12·4 | 12.15 | ch12-section-eulerian-first-kind |
| § 12·41 | 12.16 | ch12-section-beta-gamma |
| § 12·42 | 12.17 | ch12-section-trigonometrical-integrals |
| § 12·43 | 12.18 | ch12-section-pochhammer |
| § 12·5 | 12.19 | ch12-section-dirichlet-integral |

Every reference to these inside ch12 is an `xref` with `text="custom"` and the printed
label. Examples referred to as "§ 12·2 example 4" and the like point to the example's id
(for instance `ch12-example-euler-integral-4`). Other entries that cite §§ 12·x should use
these ids.

## Glyph checks (which line settled each page)

The relation signs are the slanted ⩽ ⩾ (`\leqslant`, `\geqslant`) wherever they occur.
No upright ≦ was found. The lines checked:
PDF 241, "|z| ⩽ ½N" and the display;
248, "0 ⩽ a ⩽ 1, (1−a)^n ⩾ 1−na", "1+y ⩽ e^y ⩽ (1−y)^{-1}" and "⩾ e^{−t} ⩾";
250, "−π ⩽ arg(−t) ⩽ π";
253, "0 < t ⩽ 1", "t ⩾ 1";
257, "0 ⩽ arc tan t/z ⩽ t/z", "x ⩾ δ > 0";
258, "|arg z| ⩽ ½π − Δ", "K_z ⩽ cosec 2Δ", footnote "x² ⩾ y²";
259, "|arg z| ⩽ π − Δ";
265, "x ⩾ 0, y ⩾ 0, x^m + y^n ⩽ 1";
264, "(x/a)^α + … ⩽ 1".
The < and > signs were checked on the same zooms (249, "−k > x > −k−1", "(0 > x > −1)").

a and α, page by page:
- PDF 244, 245: Latin a. The subscripted a_1 … a_k have a closed bowl and a stem (zoom of
  "a_1 + … + a_k − b_1 − … − b_k = 0", PDF 244). The same holds for "a = cos(2π/n) + …"
  and "s(a+b+s)" on PDF 245.
- PDF 248: Latin a ("Now, if 0 ⩽ a ⩽ 1", zoomed at 750 dpi).
- PDF 256: a_n is Latin (zoom of the a_n display).
- PDF 260: Latin a, "B(x, y) = ∫ a^{x−1}/(1+a)^{x+y} da" (zoom).
- PDF 262–263 (§ 12·43): Greek α. The page sets ε(α, β), t^{α−1} and "If the real
  parts of α and β" with the round, open α, and the figure's path labels a, b, c, d in
  Latin (zoom of the line "If the real parts of α and β", PDF 263).
- PDF 264 (§ 12·5): Greek α_r. Example 1 has both letters side by side: "a, b, c, α, β,
  γ, p, q, r" (zoom).
- PDF 265, Misc. Ex. 5: Latin a, next to Greek β, γ (zoom).
- PDF 266, 268, 270: see "For the reviewer" below.

ζ and ξ: PDF 256 prints φ(ζ) and "real part of ζ" in the prose, then ∫ dξ/(z+ξ)² in the
display. Both were zoomed, and each is kept as printed.

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 247, § 12·16: "since log Γ(z+1) = log z + Γ(z)". The second "log" is missing. In
  the scanned copy a reader has written "log" above the line in ink, which is not
  transcribed.
- PDF 249, § 12·21: "By partial integration we have, when z < −1". The page prints z,
  where x (the real part) is meant.
- PDF 250, § 12·22: in the integral round the circle, the closing parenthesis of
  "(cos θ + i sin θ" is set after "δe^{iθ}", inside the exponent. It is transcribed that
  way.
- PDF 255, § 12·31: the definition of J has no "dt".
- PDF 257, § 12·33: in the expansion of arc tan(t/z), the last term's denominator is
  printed z^{n−1}. The next line's φ(z) has z^{2n−1}.
- PDF 258, § 12·33: in "z^{2n−1}{φ(z) − Σ (−)^{r−1}B_r/(2r(2r−1))} < …", the sum has no
  power of z.
- PDF 265, § 12·5 Example 3: the moment of inertia is printed "−⅘(a²+b²)πabc", with the
  minus sign and 4/5 (zoomed at 900 dpi).
- PDF 261, § 12·41: in the fourth line of the display, the last integrand is
  "|f(x, y) dxdy|", with the closing bar after dxdy.
- PDF 256, § 12·32: "2iq(t) = …" where the text otherwise writes q(t, z).
- PDF 268, Misc. Ex. 35, and PDF 265, Misc. Ex. 8: "2r!" and "2n!", with no brackets.

## Faint marks read at their sensible reading (comment in the source)

- PDF 253: in "ē^{(n+1)t}" the minus sign is printed displaced, above the e. Read as
  e^{−(n+1)t}.
- PDF 257, § 12·33: "large values of  z  ". The modulus bars did not print and only the
  spaces show. Read as |z|.
- PDF 258: the bars of |arg z| at "Also it is clear that if |arg z| ⩽ ¼π" and at the end
  of § 12·33 are faint or missing. The bars of |z|^{−2} are faint. A speck stands after
  "cosec".
- PDF 259, Example of § 12·33: a speck after "(x+n−1)" is not a sign.
- PDF 264, § 12·5: the "dv" after dτ_2 is very faint. The integral needs it.
- PDF 266, Misc. Ex. 16: the minus sign before "za" in e^{−za} is faint.
- PDF 250: a reader's ink note "= |R(z)|" after "−R(z)" is not transcribed.

## For the reviewer (a or α undecided by shape)

On PDF 266, 268 and 270 several letters are set in a heavier type in which a and α are
hard to tell apart. All of them are transcribed as **Latin a**. That reading is certain
where the stem is visible, and chosen for consistency elsewhere:
- PDF 266, Misc. Ex. 11: "−½π < a < ½π", "cos a", "sin a", "cos ax". The condition line
  clearly shows a Latin a.
- PDF 266, Misc. Ex. 16, first line: "e^{−a} − e^{−za}", "da". The heavy glyph looks
  rounder, rather like α. The second line's "(1+a)" and "da/a" are clearly Latin.
- PDF 268, Misc. Ex. 29: "when a is real", "cos 2a", "cos² a".
- PDF 268, Misc. Ex. 30: "if a > 0, β > 0", "t^{a−1}". The pairing with β suggests α, but
  "ψ(½ + ½a)" in the same example shows a Latin a with a stem.
- PDF 270, Misc. Ex. 47: "{Γ(a)}^{−1}" and "powers of a". The final "a." curls out at the
  right like α.

Other judgments to check:
- PDF 244, § 12·12: the Example has no number, so it is `ch12-example-difference-equation`.
- PDF 250 and 251: the § 12·21 Example and the § 12·22 Examples are marked as small type.
- The figures' widths (65% and 85%) are estimated from the printed size.

## Conventions to add

- Decimals inside mathematics: `0{\cdot}5772157`, following ch1 and appendix. A negative
  characteristic is `\bar{1}{\cdot}9472391` (PDF 259).
- "arc tan" is `\arctan`, "arc cot" is `\operatorname{arc\,cot}`, and "cosec" is
  `\operatorname{cosec}`.
- Hankel's contour notation is `\int_{\infty}^{(0+)}`, and Pochhammer's is
  `\int_P^{(1+, 0+, 1-, 0-)}`.
- A footnote on an entry of a chapter's References is given as the biblio's
  `<note><p>…</p></note>`, since `biblio` allows no `fn`.
- A figure the book prints with no label or caption gets an empty `<caption/>`.
- A dot product of numbers printed on the baseline ("1 . 2 … n") is `1 \,.\, 2 \ldots n`,
  as in ch11.
