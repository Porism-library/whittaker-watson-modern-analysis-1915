# Manifest: Chapter IX, Fourier series (ch9)

Printed pages 160–187, PDF 172–199 (printed = PDF − 12). It begins with the chapter heading at the top of PDF 172 and ends with Miscellaneous Example 27 at the foot of PDF 199. Chapter X starts on PDF 200.

## 1. Front matter

- Heading: "CHAPTER IX" / "FOURIER SERIES" (PDF 172). There is no byline, abstract or date.

## 2. Divisions

The decimal articles are flat `section`s, as ch2 does it. PreTeXt numbers them 1, 2, 3, ...; the printed label goes in an `Original` comment, and every reference is an `xref` that carries the printed label.

| printed | title | PDF | xml:id |
|---|---|---|---|
| § 9·1 | Definition of Fourier series | 172 | ch9-section-definition |
| § 9·11 | Nature of the region within which a trigonometrical series converges | 173 | ch9-section-region-of-convergence |
| § 9·12 | Values of the coefficients in terms of the sum of a trigonometrical series | 175 | ch9-section-coefficients |
| § 9·2 | Féjer's theorem (small capitals) | 176 | ch9-section-fejer |
| § 9·21 | Riemann's lemma | 178 | ch9-section-riemann-lemma |
| § 9·22 | Lebesgue's lemma | 179 | ch9-section-lebesgue-lemma |
| § 9·23 | Dirichlet's statement of Fourier's theorem (small capitals) | 179 | ch9-section-dirichlet |
| § 9·24 | Uniformity of convergence of Fourier series | 181 | ch9-section-uniformity |
| § 9·3 | The representation of a function by Fourier series for ranges other than (−π, π) | 183 | ch9-section-other-ranges |
| § 9·31 | The cosine series and the sine series | 183 | ch9-section-cosine-sine |
| § 9·4 | The nature of the coefficients in a Fourier series | 185 | ch9-section-coefficients-nature |
| § 9·41 | Differentiation of Fourier series | 186 | ch9-section-differentiation |
| § 9·42 | Determination of points of discontinuity | 187 | ch9-section-discontinuity |
| § 9·5 | The Hurwitz-Liapounoff theorem concerning Fourier constants | 187 | ch9-section-hurwitz-liapounoff |
| § 9·6 | Riemann's theory of trigonometrical series | 189 | ch9-section-riemann-theory |
| § 9·61 | Riemann's associated function | 189 | ch9-section-associated-function |
| § 9·62 | Properties of Riemann's associated function; Riemann's first lemma | 190 | ch9-section-riemann-first-lemma |
| § 9·621 | Riemann's second lemma | 192 | ch9-section-riemann-second-lemma |
| § 9·63 | Riemann's theorem on trigonometrical series | 192 | ch9-section-riemann-theorem |
| § 9·631 | Schwartz' lemma | 193 | ch9-section-schwartz-lemma |
| § 9·632 | Proof of Riemann's Theorem | 193 | ch9-section-proof-riemann-theorem |
| § 9·7 | Fourier's representation of a function by an integral | 194 | ch9-section-fourier-integral |
| References | | 196 | ch9-references |
| Miscellaneous Examples (1–27) | | 196–199 | ch9-examples (ch9-misc-example-N) |

## 3. Numbered and unnumbered items

The chapter prints no equation numbers. Its theorems are unlabelled italic statements, and all are marked up as blocks:

- theorem: ch9-theorem-fejer (§ 9·2), ch9-theorem-dirichlet (§ 9·23), ch9-theorem-uniformity (§ 9·24, small type), ch9-theorem-hurwitz-liapounoff (§ 9·5), ch9-theorem-associated-converges (§ 9·61), ch9-theorem-riemann (§ 9·63)
- lemma: ch9-lemma-riemann (§ 9·21), ch9-lemma-lebesgue (§ 9·22), ch9-lemma-cantor (§ 9·61, titled "Cantor's lemma"), ch9-lemma-riemann-second (§ 9·621), ch9-lemma-schwartz (§ 9·631)
- corollary: ch9-corollary-uniform-fourier (§ 9·12), ch9-corollary-fejer-uniform (§ 9·2), ch9-corollary-riemann-cos (§ 9·21), ch9-corollary-dirichlet-cos-sin (§ 9·23), ch9-corollary-parseval (§ 9·5, titled "Parseval's theorem")
- example: ch9-example-region-1..3 (§ 9·11), ch9-example-dirichlet-1..4 (§ 9·23), ch9-example-cosine-sine-1..5 (§ 9·31), ch9-example-riemann-first-lemma (§ 9·62), ch9-example-fourier-integral (§ 9·7)
- note: ch9-note-uniformity (§ 9·24, "Note.")
- Riemann's first lemma (§ 9·62) is stated in italics inside a running sentence and is left as prose with `em`.

## 4. Numbering

This is a book, so PreTeXt's chapter-prefixed numbering applies (publication file: divisions level 3, blocks level 2). The printed labels are kept in comments.

## 5. Macros and notation

No new macros. The entry uses `\cosec` (already defined), `\varlimsup` (the barred lim on PDF 177), `\mathrm{arc\,tan}`, `\genfrac{}{}{0pt}{}{\sin}{\cos}` (PDF 188), `(-)^{n}` and `P\int` (conventions).

## 6. Bibliography

There are four raw `biblio` entries (ch9-biblio-riemann, -hobson, -lebesgue, -de-la-vallee-poussin) and no DOIs (the works date from 1876 to 1912).

## 7. Figures and tables

None.

## 8. Render risks

`\varlimsup`, `\genfrac` and `cases` inside `md`. All three are standard amsmath and MathJax.

## 9. Unreadable

Nothing is unreadable. Faint infinity signs and broken figures are listed in the notes.

## 10. What looks wrong in the original (kept as printed)

See notes.md.

## 11. Judgments

See notes.md.

## 12. Advice for the authors

Not applicable (1915).
