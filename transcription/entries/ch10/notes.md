# Notes: ch10, Chapter X, Linear differential equations

PDF 200–216, printed pages 188–204. File: `source/entries/ch10.ptx`.

## What was done

- I read the skill, `scans.md`, `pitfalls.md`, `identifiers.md`, `conventions.md`, and the
  finished ch1 and appendix entries, so that markup matches them: run-in sections as `section`,
  examples as `example`, Miscellaneous Examples as `exercises`, References as raw `biblio`,
  XREF comments in the appendix's form.
- I took the prose from `./scan pagetext` and checked it against the closeups. I read the
  mathematics from the closeups and settled look-alike glyphs and relation signs on about 60
  zooms (in `zoom/`).
- **Page 207 (printed 195):** its closeup `207-1.png` is a broken 40-pixel image, and there is
  no `207-2.png`. I read the whole page from zooms `p207a`–`p207e`.
- `./scan validate`: clean, and every reference has its target. No macros were added to
  `main.ptx`.
- Displays, counted on each page against the file: 200: 3, 201: 6, 202: 5, 203: 6, 204: 5,
  205: 7, 206: 4, 207: 9, 208: 6, 209: 3, 210: 3 (plus the table), 211: 14, 212: 6, 213: 5,
  214: 5, 215: 11, 216: 9.

## Glyph checks (which line settled each page)

- **a / α**
  - PDF 201: "where a₀, a₁ are arbitrary constants" (zoom a201): Latin a.
  - PDF 203: "where α, a₁, a₂, … are constants" (a203): both shapes side by side.
  - PDF 204: the line "a₁{(α+1)² …} + αp₁ + q₁ = 0" (a204), and "when α has been chosen" (a204b).
  - PDF 209: the general equation (e209): exponents α_r, singularities a_r.
  - PDF 210: "α + β = 2(α₁ + α₂), αβ = …" (a210) is α throughout; D = (Aa₁² + …) (a210b) and
    "writing a₁ = a₂" (a210c) are Latin.
  - PDF 211: examples 1, 3, 4, 5, 6 (zooms x1–x6, y1, y4, y6). In y4 the Latin a₁ = a₂ (with a
    stem) stands beside the round α₁ = … = α₄. So: Ex. 1 α₁ = … = α₄ = 0; Ex. 3 a₁ = a₂ = 0,
    a₃ = a₄ = 1, α₁ = α₂ = α₃ = 0, α₄ = ¼; Ex. 4 a₁ = a₂ = 0, α₁ = … = α₄ = 0, a₃ = a₄ → ∞;
    Ex. 5 a₁ = 0, α's = 0, a₂ = a₃ = a₄ → ∞; Ex. 6 α_r = 0, a_r → ∞. The shapes are small and
    worn; the reading also fits the mathematics. **Reviewer: please confirm on PDF 211.**
  - PDF 212: the convention's own line (exponents α, α′; β, β′; γ, γ′).
  - PDF 215, Misc. Ex. 4 (n1–n6, at 600 dpi): 1 − α_r − β_r; α_rβ_r; Σ(α_r + β_r); Σ(a_rD_r + α_rβ_r);
    Σ(a_r²D_r + 2a_rα_rβ_r); "exponents α_r, β_r". In n4 a_r and α_r stand side by side.
  - PDF 216: see the open questions below.
- **⩽ / < / ⩾**
  - PDF 201: |v_n| ⩽ … (le201); the chain is ⩽, ⩽, < (le201b, l201c, l201d); |v_n(z)| ⩽ μMⁿr_b²ⁿ/n!.
  - PDF 205: M ⩾ 1 (r205a); |a₁| = … < … < M/r (r205b); |s + 1| ⩾ 1 (r205c);
    |1 + sm⁻¹| ⩾ 1 (r205d); the |a_m| chain is =, ⩽, <; |a_m| < … < … (r205e); |a_n′| < (k205).
  - Elsewhere there are only plain < and > in moduli (|z| < 1, PDF 207; |z| > 1, PDF 208).
- **κ** (PDF 205–206): an x-height letter with no ascender, the upper bound κ. Written `\kappa`.
  The k/κ convention asks for such a letter to be flagged, so here it is. The mathematics
  makes it plain.
- **ν** (PDF 216, Misc. Ex. 9): "2(ν − μ)", "μ + ν = 3" (q9, q9b). It is the Greek ν, paired
  with μ, and written `\nu`. The conventions saw no ν and ask a reviewer to confirm any.
- **ζ / z**: ζ throughout 10·2, 10·32 and 10·6 is clear on the closeups.

## Open questions for a reviewer (these change the mathematics)

1. **PDF 209, the quadratic for μ (10·6).** A short, faint bar stands above the first plus sign
   (zoom m209), so that "μ² + μ{…}" can look like "μ² ∓ μ{…}". I transcribed +. The bar is
   shorter and lighter than a minus sign. Footnote ‡ on the same page (μ₁ + μ₂ + Σ(α_r + β_r) = 3)
   needs +. A comment in the source says this.
2. **PDF 216, Misc. Ex. 7.** In "by taking α = 1" the letter has the shape of α (zoom q7c): a
   round bowl with no stem. The italic a's in the display just above are Latin, and the
   mathematics wants a. I transcribed `\alpha`, as printed, with a comment.
3. **PDF 216, Misc. Ex. 11.** In "where α may have any constant value" the letter likewise has
   the shape of α (q11b). cos²a and sin²a in the display are Latin a (q11). I transcribed
   `\alpha`, with a comment. If a reviewer reads both of these as italic a, change them to `a`.
4. **PDF 215, Misc. Ex. 2.** In u₂ = u₁ log z − z^{3/2}/16 + …, the numerator of the exponent is
   tiny and blurred (zooms f215, g215). It reads as 3, so I transcribed 3/2. The mathematics
   (a double exponent ½) would give z^{5/2}.

## What looks wrong in the original (kept as printed; each confirmed on a zoom)

- PDF 202: "Σ Aₙ(z − b)ⁿ. substitute": a full stop where a comma is expected.
- PDF 203, 10·21 Ex. 1: u₂ = z − (5/24)z³ **+** (15/128)z⁵ − …. The recurrence gives −15/128
  (zoom h203b shows +).
- PDF 205: |a_n′| < Mⁿκⁿr^{−m}, with r^{−m} where r^{−n} is expected (zoom k205).
- PDF 205: the sum in w₁(z) has no upper limit ∞; the sum in w₂(z) has one (zoom w205).
- PDF 206: ζ = A + B∫{1 + Σ (z − c)ⁿ}(z − c)^{−s−1}dz has no gₙ in the sum, though the next line
  uses gₙ (zoom g206).
- PDF 209, footnote §: "der zweiter Ordnung" (for zweiten). The same is in the References
  (PDF 214).
- PDF 207: "analytic at all points of C (c excepted)": C is not defined. Kept.

## Faint marks kept at their sensible reading (not questions)

- PDF 205: in "|1 − s|⁻¹, |1 − ½s|⁻¹, |1 − ⅓s|⁻¹" the opening bar of the first modulus and
  the closing bar of the second are faint (r205f). Kept, with a comment.
- PDF 216, Misc. Ex. 10: the bars of √F(z) and √z(1 − z) are faint and broken (q10). They are
  read as covering F(z) and z(1 − z), with a comment.
- PDF 209, footnote ‡: a speck before μ₁ ("relation-μ₁") is not a sign; it is left out.

## Marks that are not the book's

- PDF 211: a reader's pencil marks: small figures under the subscripts of a₂ and a₄ in
  example 3, and "ζ(ζ−1)" written under the first display of example 3. Not transcribed; a
  comment in the source says they are there.
- Marginal ticks and dots before some examples (PDF 203, 204, 207, 211, 213) are a reader's.
  Left out.

## Judgments

- **Structure.** Every printed section, including 10·21, 10·31, 10·32, 10·71 and 10·72, is a
  sibling `section`, as in the appendix entry (A·11 etc.). See "Renumbered divisions" below.
- **Footnotes on headings.**
  - 10·1 (*) and 10·2 (†): hung on the first words of the section, with a comment (convention).
  - 10·6, footnote † on "Stokes" in the last cell of the table: PreTeXt allows no footnote
    there, so it hangs on "in the last column" in the next paragraph, with a comment.
- **The scheme on PDF 210**: a bare `tabular` with no number or caption, since the original
  gives it none. The rules are approximate: a vertical rule after the labels, after (a) and
  after (c), and rules round the table and under the header. That is typography.
- **Hand labels.** (A), (B), (I) and (II) use `\tag`. (I) and (II) are printed at the left of
  their displays; PreTeXt sets the tags at the right. The words "(I) that if" and "Also (II)"
  are xrefs to them.
- **Italics.** The statement in 10·2 ("Then at all points of this domain", "Therefore v(z)
  is …", "and, from the value obtained …", "where a₀, a₁ are arbitrary.") is set as `em` in
  prose, since the original gives it no theorem heading. It is italic prose inside an
  argument, not a set-off statement.
- **Small type.** The note in 10·21 ("[Note. …]") and all the examples are in small type in
  the original; a comment marks it.
- **Small capitals.** Author names in the References and roman numerals in small capitals
  (lxvi, Bd. lxxv., vol. iv., Chap. i., ii., vii., xxv.) are set in ordinary case, lower-case
  for the numerals, following ch1. "Chapters xv—xix" link to ch15 and ch19.
- **Dots.** "3 . 4", "1 . 3 … 2n − 1", "2^{2n} . (n!)²", "(z − c) . P(z − c)", "|…| . |…|" are
  printed as baseline dots and written `\,.\,`.
- **The sequence of equations** on PDF 204 keeps the printed dotted line as a row of
  `\ldots`.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| § 10·1 | 10.1 | ch10-section-ordinary-singular-points |
| § 10·2 | 10.2 | ch10-section-solution-ordinary-point |
| § 10·21 | 10.3 | ch10-section-uniqueness |
| § 10·3 | 10.4 | ch10-section-regular-points |
| § 10·31 | 10.5 | ch10-section-convergence |
| § 10·32 | 10.6 | ch10-section-second-solution |
| § 10·4 | 10.7 | ch10-section-large-values |
| § 10·5 | 10.8 | ch10-section-irregular-confluence |
| § 10·6 | 10.9 | ch10-section-mathematical-physics |
| § 10·7 | 10.10 | ch10-section-three-singularities |
| § 10·71 | 10.11 | ch10-section-transformations-p |
| § 10·72 | 10.12 | ch10-section-p-hypergeometric |
| § 10·8 | 10.13 | ch10-section-two-singularities |

The examples are renumbered by PreTeXt too (Example 1 of § 10·6 is ch10-example-lame-1, and
so on); the printed numbers are in the `Original` comments. References from other chapters to
"§ 10·7 example" and the like should target `ch10-example-hypergeometric-scheme` etc.

## Cross-references to other entries (written as printed, with XREF comments)

§ 5·22, § 3·34, § 5·3, § 3·73, § 5·5, § 5·2 cor. 2 footnote, § 5·23, § 2·53, § 2·38, § 5·62,
§ 16·3, § 19·1, §§ 15·13, 15·5, § 17·11, § 16·5, § 19·5.

## Conventions to add

- Riemann's P-scheme: `P\begin{Bmatrix} a \amp b \amp c \amp \\ \alpha \amp \beta \amp \gamma \amp z \\ \alpha' \amp \beta' \amp \gamma' \amp \end{Bmatrix}`, with an empty fourth column in the
  first and third rows. Chapters XIV and XV will meet it again.
- A baseline dot used as multiplication (3 . 4, a . b): `\,.\,`, as ch1 already does
  (ab\,.\,c).
- Lower-case roman numerals for small-capital volume numbers in footnotes and References, as
  ch1 does.
