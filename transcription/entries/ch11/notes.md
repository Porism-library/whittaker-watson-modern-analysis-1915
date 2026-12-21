# Notes: Chapter XI, Integral equations (ch11)

PDF 217-237, printed pp. 205-225. File: `source/entries/ch11.ptx`. `./scan validate`: clean,
every reference has its target. No macros added to `main.ptx`. No figures.

## What was done

- Pass 1: read the OCR text of PDF 217-237 and every close-up, and wrote `manifest.md`.
- Pass 2: transcribed page by page. Prose comes from the OCR, checked against the close-ups.
  Mathematics comes from the close-ups, with 600-dpi zooms (in `zoom/`) for the look-alike
  glyphs and every dense or doubtful place. Page comments `<!-- page N (PDF M) -->` are at
  each page start.
- Displays counted per page against the scan; they agree on every page (3, 4, 4, 6, 8, 8, 11,
  9, 6, 7, 6, 9, 7, 8, 9, 9, 7, 8, 8, 6, 13 for PDF 217-237). There is one exception: the
  display in footnote † of PDF 219 is inline (`\displaystyle`), because PreTeXt allows no `md`
  inside an `fn`.
- Structure follows ch10: every decimal section is a `section`; the examples inside sections
  are `example`; the Miscellaneous Examples are `exercises`/`exercise`, with the attribution
  as its own paragraph; References are raw `biblio`. Passages in small type are marked
  `<!-- Small type in the original -->`.
- Pass 3: `./scan validate` is clean.

## Glyph checks (the line that settled each page)

- **a / α.** Italic a everywhere except where noted:
  - PDF 218, `a_{mr}` in "where a_mr is real".
  - PDF 221, `|a_n| < n^{½n} M^n.(b − a)^n`.
  - PDF 225, the lower limit "−a".
  - PDF 230, "Now choose α so that α² ∫ …" is **α**: open bowl, crossed tails. The lower
    limit a on the same line is a.
  - PDF 231, `α_1 φ_1(x) + α_2 φ_2(x) + … ≡ 0` is **α**, and so are the coefficients α_p
    after it.
  - PDF 234, `ψ(x) = Σ_m a_m φ_m(x)` is a, and `a_n φ_n` in § 11·71 is a.
  - PDF 237, Ex. 4: `(a² + k² cos² x)` is a, with a closed bowl and a hook (compare the α on
    PDF 230).
- **⩽ / ≦, ⩾ / ≧.** Every page prints the slanted single-bar form, so it is written
  `\leqslant` / `\geqslant`. Pages and lines checked:
  - 218 "a ⩽ x, y, ξ ⩽ b"
  - 219 "when a ⩽ x ⩽ b"
  - 221 Ex. 1: there is no ⩽ on the page
  - 222 "a ⩽ x ⩽ b" (close-up)
  - 223 Ex. 3 "(y ⩽ x)"
  - 224 "a ⩽ x, y ⩽ b"
  - 226 "(l ⩾ 0, …)" and "m − 1 ⩾ l"
  - 227 "ξ ⩽ x"
  - 228 the small-type bound "… ⩽ |λ|^m …"
  - 229 "2^{n−1} < p ⩽ 2^n" and "U_{2n+2}U_{2n−2} ⩾ U_{2n}²"
  - 232 "λ_0 Σ{φ_m(x)}² ⩽ ∫ …"
  - 233 "a ⩽ x ⩽ b, a ⩽ y ⩽ b"
  - 235 "(0 < μ < 1, a ⩽ x ⩽ b)" and "−π ⩽ x ⩽ π"
- **≠** (= with a stroke, looking like ‡) on PDF 220, 223, 225, 230, 232: written `\neq`, as
  the survey says. **≢** on PDF 226 "(g_l ≢ 0)": ≡ with a stroke, written `\not\equiv`.
- **ν (for the reviewer).** The conventions say no ν was seen and that a reviewer should be
  asked. Two places:
  - PDF 220 and its displays: `x_μ, x_ν`, "if μ ≠ ν". These are paired with μ as indices, and
    are written `\nu`.
  - PDF 229-230 (§ 11·51): "U_4/U_2 = ν", "ν^n", "ν^{−1}", "|λ| = ν^{−½}". Written `\nu`.
    At 800 dpi (`zoom/p229-nu2.png`) the letter is heavier and pointed at the bottom, unlike
    the Latin v of "v(x) + iw(x)" on PDF 232 (`zoom/p232-v2.png`), which is lighter and
    rounded. μ is used just before it.

  Please confirm both.
- **χ (for the reviewer).** PDF 236 (§ 11·81): "a new variable χ in place of ψ, defined by
  sin χ = sin θ sin ψ", together with "cos χ dχ" and "√(sin²θ − sin²χ)". The letter descends
  below the line and is distinct from the italic x printed beside it ("x sin χ"). It is
  written `\chi`. The conventions ask for a reviewer on any χ.
- **φ** is written `\phi`, the closed form the scan prints. **ψ** (PDF 233-236) is `\psi`.
  **Φ** (§ 11·71) is `\Phi`. **Λ** (PDF 231-232) is `\Lambda`.

## Looks wrong in the original (kept as printed)

Each was confirmed on a zoom:

1. PDF 221: "Write n^{½} M^n (b − a)^n = n! b_n". The exponent of n is ½, while the bound
   above it and the limit that follows need ½n (`zoom/p221-write.png`).
2. PDF 220: "the limiting form for δ^{−1} D(x_μ, x_ν)" prints D, not D_n.
3. PDF 224, § 11·21 Ex. 5: "D(x, y, λ)", with a comma before λ.
4. PDF 225: in the second display, `{K(x, ξ_1) + k(x, ξ; λ)}` has ξ where ξ_1 is meant.
5. PDF 225: in "and so λ∫_a^b k f dξ = −λ ∫_{−a}^{b} K(x, ξ_1) φ(ξ_1) dξ_1" the lower limit
   is printed −a (`zoom/p225-lower.png`).
6. PDF 226: "Substituting … in the result of § 11·21 example 2, viz. D(x, y; λ) = λD(λ)K(x, y)
   + λ∫K(x, ξ)D(ξ, y; λ)dξ". That formula is the result of example 1. The xref follows the
   printed text (example 2).
7. PDF 228: "∫ K_m(x, ξ′) K_n(ξ′, ξ) dξ′ = K_{m+n}(ξ, ξ′)". The right-hand side prints
   (ξ, ξ′), not (x, ξ) (`zoom/p228-Kmn.png`).
8. PDF 231: on the right of the first display of § 11·61, the square bracket
   `[φ_m(y) ∫ K(x, ξ) φ_m(ξ)]²` has no dξ.
9. PDF 237, Ex. 8: "the corresponding characteristic numbers being 1, h^m, h^m" is printed
   with positive exponents (`zoom/p237-ex8.png`).
10. PDF 237, Ex. 6: the integrand is printed ξ^{x−ξ} (`zoom/p237-ex6.png`).
11. PDF 235: § 11·81 states the range as −π ⩽ x ⩽ π, as printed.

## Faint or worn marks (sensible reading, with a comment in the file)

- PDF 221: the closing bar of `|K(x, y)| < M` is not visible; there is only a speck where it
  should be. The bar is supplied (`zoom/p221-Kbar.png`).
- PDF 221, the second lim: the subscript reads like "n → x". PDF 233-234 have several small ∞
  over sums that print thin in the same way: on PDF 234 one ∞ is clearly ∞ and the next looks
  like an x (`zoom/p234-sums.png`, `p234-hence.png`). All are read as ∞.

## For the reviewer: a reading that changes the mathematics

- **PDF 232, display (1).** The upper index of the second φ on the left is worn. It reads
  (1), as the argument needs and as the right side and display (2) print, but its foot could
  be taken for a 2 (`zoom/p232-eq1b.png`). Transcribed as φ^{(1)}, with a comment.

## Judgments

- The subscripts on PDF 229 (§ 11·5) are read as K_{2^n} and K_{2^{n−1}}. In the second, the
  small 2 sits at subscript level with n−1 raised beside it (`zoom/p229-K2n.png`).
- Theorem-like blocks without numbers in the original:
  - Corollaries: § 11·11, § 11·21 and § 11·23, as `corollary`.
  - Schmidt's theorem (§ 11·51): a `theorem`. The section is titled "Schmidt's theorem".
  - The italic statement opening § 11·81: a `theorem` (reviewers' standing rule).

  The arguments that follow them are plain paragraphs, since no "Proof" is printed. The
  corollary of § 11·11 includes its "since …" reasoning in the statement, as the print runs
  it together.
- The italic conclusion "Hence if the function f(x) … is the solution of Fredholm's
  equation" (§ 11·71) is part of a paragraph beginning "Hence", so it is kept as `em`, not a
  block.
- Footnotes printed on headings are hung on the first words of the section or of the
  statement: 11·2 (*), 11·4 (†), 11·51 (*), 11·7 (*), 11·81 (§).
- The footnote on "Association*" in the References cannot be an `fn` inside a `biblio`, so its
  text is the biblio's `note`.
- The page reference "See example 7, p. 225" (footnote, PDF 227) is
  `<xref ref="ch11-example-7" text="custom">p. 225</xref>`.
- Cross-references to other entries carry `<!-- XREF: … -->`:
  - ch2 § 2·34
  - ch3 §§ 3·34, 3·35
  - ch4 §§ 4·2 (and example 1), 4·3, 4·51 (and corollary), Chapter iv example 10
  - ch5 §§ 5·4, 5·64
  - ch6 §§ 6·24 ex. 1, 6·31 ex. 1
  - ch9 § 9·7
  - ch15 § 15·14
  - ch19 § 19·21
- "Note" (PDF 230) is set in small capitals in the original and written "[Note. …]", as in
  ch10.

## Renumbered divisions

Decimal sections become PreTeXt sections numbered in sequence. Every reference to them in
this entry is an `xref` with the printed label.

| printed | PreTeXt | xml:id |
|---|---|---|
| § 11·1 | 11.1 | ch11-section-definition |
| § 11·11 | 11.2 | ch11-section-algebraical-lemma |
| § 11·2 | 11.3 | ch11-section-fredholm-equation |
| § 11·21 | 11.4 | ch11-section-fredholm-solution |
| § 11·22 | 11.5 | ch11-section-reciprocal-functions |
| § 11·23 | 11.6 | ch11-section-homogeneous |
| § 11·3 | 11.7 | ch11-section-first-second-kinds |
| § 11·31 | 11.8 | ch11-section-volterra-equation |
| § 11·4 | 11.9 | ch11-section-successive-substitutions |
| § 11·5 | 11.10 | ch11-section-symmetric-nuclei |
| § 11·51 | 11.11 | ch11-section-schmidt-theorem |
| § 11·6 | 11.12 | ch11-section-orthogonal-functions |
| § 11·61 | 11.13 | ch11-section-orthogonal-homogeneous |
| § 11·7 | 11.14 | ch11-section-development-symmetric |
| § 11·71 | 11.15 | ch11-section-solution-series |
| § 11·8 | 11.16 | ch11-section-abel-equation |
| § 11·81 | 11.17 | ch11-section-schlomilch-equation |

Examples inside sections: ch11-example-2-1, -2-2 (§ 11·2); -21-1 … -21-5 (§ 11·21); -23-1,
-23-2 (§ 11·23); -6-1, -6-2 (§ 11·6); -7-1 (§ 11·7). Miscellaneous Examples: ch11-example-1 …
-8. Displays (1), (2) on PDF 232: ch11-eq-1, ch11-eq-2, hand-labelled with `\tag`.

## Conventions to add

- ≢ (≡ with a stroke): `\not\equiv` (PDF 226).
- A determinant's dotted row: a row of `\cdots`, one per column, inside `vmatrix`
  (PDF 218, 220, 221, 222).
- ν and χ do occur (PDF 220, 229-230; PDF 236): `\nu`, `\chi`, settled by shape as described
  above.
- A display inside a footnote: inline `<m>\displaystyle …</m>`, with a comment (PDF 219).
- A footnote on a References entry: the biblio's `<note><p>…</p></note>` (PDF 236).
