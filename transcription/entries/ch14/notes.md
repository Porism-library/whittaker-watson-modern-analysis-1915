# Notes: Chapter XIV, The hypergeometric function (PDF 287–307)

## What was done

- Pass 1: read the OCR text (`./scan pagetext`) and every page's close-ups; manifest in
  `manifest.md`. The close-ups for the single-part pages 289, 291, 297, 303, 305 were
  broken (each shows only a few pixels); those pages were read from `./scan zoom` strips
  at 216–232 dpi instead, with tighter zooms where needed.
- Pass 2: the whole chapter in `source/entries/ch14.ptx`, from the chapter heading
  (PDF 287) to the end of Miscellaneous Example 28 (PDF 307). Prose from the OCR checked
  against the images; all mathematics from the images. Page comments at every printed
  page. Markup follows ch12/ch13 (sections for all articles; small-type parts marked by
  comments; examples as `example`; Miscellaneous Examples as `exercises`; References as raw
  `biblio`).
- Pass 3: `./scan validate`: clean; every reference has its target.
- No macros added to `main.ptx`; no figures.

## Renumbered divisions

All articles are `section`s, numbered by PreTeXt in order (every reference to them is an
`xref` with the printed label as custom text):

| printed | PreTeXt | xml:id |
|---|---|---|
| § 14·1 | 14.1 | ch14-section-hypergeometric-series |
| § 14·11 | 14.2 | ch14-section-value-at-unity |
| § 14·2 | 14.3 | ch14-section-differential-equation |
| § 14·3 | 14.4 | ch14-section-riemann-p-equation |
| § 14·4 | 14.5 | ch14-section-relations |
| § 14·5 | 14.6 | ch14-section-barnes-integrals |
| § 14·51 | 14.7 | ch14-section-continuation |
| § 14·52 | 14.8 | ch14-section-barnes-lemma |
| § 14·53 | 14.9 | ch14-section-connexion |
| § 14·6 | 14.10 | ch14-section-riemann-contour-integral |
| § 14·61 | 14.11 | ch14-section-double-circuit |
| § 14·7 | 14.12 | ch14-section-contiguous |

Cross-references to other entries: ch10, ch12, ch13 sections are `xref`s (those files are
transcribed); references into ch2, ch3, ch4, ch5, ch15 are printed text with
`<!-- XREF: ... -->` (§§ 2·38, 2·53, 3·71, 4·2, 4·51, 4·7, 5·3, 5·32, 5·4, 15·21).

## a / α, page by page (the line that settled each page)

- PDF 287: only Latin a (F(a, b; c; z), closed bowl with stem); β in the three
  displays is unmistakable.
- PDF 288: only Latin a (§ 14·11, parameters of F).
- PDF 289: Example of § 14·2 zoomed at 464 and 1200 dpi: "+a" (stem) against "−α" and
  "F(a + α, b + α; α − β + 1; z)". Riemann's equation: α, α′ exponents, a, b, c points.
- PDF 290–291: exponents of u_1–u_24 zoomed at 500 dpi; exponents α, β, γ; points a, b, c.
- PDF 292: (z − a)^α and P^(α) zoomed at 450 dpi.
- PDF 293–294: Latin a in Γ(a + s), |s|^{a+b−c−1} (zoomed 433 dpi).
- PDF 295: Barnes' lemma: R(α + β + γ + δ − 1) zoomed at 1200 dpi and the footnote
  "α, β, γ, δ", compared with "a + α" on PDF 289: all α. § 14·51 and its corollary: a.
- PDF 296: R(α + β + γ + δ − 1) < 0 (α, rounded) against Γ(a + t) of § 14·53 (a, stem),
  both zoomed at 700 dpi.
- PDF 297: numerator (α+β+γ){(α+β+γ+1)z + Σa(α+β′+γ′−1)} zoomed at 406 dpi; the letter
  after Σ is read as Latin a (summed over the singular points).
- PDF 298: exponents zoomed 314–1200 dpi; α, β, γ throughout.
- PDF 299: exponents of (z − a)^α and the scheme integral: α. **For a reviewer:** in
  t^{a−c}, (t − z)^{−a}, t^{1−c+a}, (t − z)^{−1−a}, (1 − uz)^{−a} the small superscript
  shape does not settle a/α (the superscript α of (z − a)^α on the same page looks the
  same); a is written, as the scheme P{0 ∞ 1; 0 a 0; 1−c b c−a−b} requires.
- PDF 300: (α + β + γ)(a − z)/(t − a) zoomed at 541 dpi; I = (a − b)^β ... P^(α).
- PDF 301: see "misprints": "(a + β + γ)" in the symmetry fraction has a clear Latin a.
- PDF 302: Corollary "α + p, α′ + q" zoomed at 650 dpi: α. Example 2 zoomed at 1100 dpi:
  "if α is", "α + β", and the second "F(α," have the rounded α; **for a reviewer:** the
  first "F(a," of the line is lighter and looks more like a Latin a; read as α with the rest.
- PDF 303: "+ αβy = 0" (Ex. 6) and "Γ(α)Γ(β)" (Ex. 9) zoomed at 1000–1100 dpi: α in
  Examples 6–9; Examples 3–5 are Latin a, b, c.
- PDF 304: Ex. 12 "F{2α, 2β; ...}" (812 dpi): α; Ex. 14 "F(a, 3a − 1; 2a; −ω²)"
  (975 dpi): Latin a. α in Examples 12, 13, 16, 17; a in 11, 14.
- PDF 305: Ex. 18 "Γ(α)Γ(β)" and Ex. 19 integrand (650–700 dpi): α.
- PDF 306: Ex. 22 "α_m = α(α + 1)…" (590 dpi): α. Examples 23–25 print both letters; read
  letter by letter (450–600 dpi), see the comment in the file. **For a reviewer:** Ex. 24's
  R_n = (−)^n a(a+1)…(a+n−1)/n! is written with Latin a (the shape is not decisive; the
  statement is in a).
- PDF 307: Ex. 25 continued: G(x) and ρ_n read with α (**for a reviewer:** the first
  letter of ρ_n's numerator is lighter); Ex. 27 F(α, α − δ + 1, …) (573 dpi): α; Ex. 28
  R(α), α(α + 1)… (375 dpi): α.

## Relation signs

Every "less than or equal" in the chapter is the slanted ⩽ (`\leqslant`): zoomed on PDF
288 (0 ⩽ x < 1, the ⩽ ⩽ < chain), 293 (|arg z| ⩽ π − δ; 0 ⩽ |θ| ⩽ ¼π; ¼π ⩽ |θ| ⩽ ½π),
294 (|arg(−z)| ⩽ π − δ), 303 (k ⩽ R(α + β − γ) < k + 1, read on a 232-dpi strip). No ≦,
≧ or ⩾ in the chapter.

## Greek ν (conventions: "ask a reviewer")

- PDF 305, Example 19: the variable of integration is a Greek ν (rounded, with a curl at
  the top right), written `\nu`. **For a reviewer.**
- PDF 306–307, Examples 23 and 25: ν ("ν is an integer", "ν and α are respectively the
  integral and fractional parts"), same shape; written `\nu`.
- PDF 307, Example 26: f_n(x, y, v): an italic Latin v (pointed at the bottom), written `v`.

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 296: "F(α + γ; β + γ; 1 − δ + γ; 1)" with a semicolon after the first element (the
  line above has a comma).
- PDF 300: "if z lie in a circle whose centre is a circle not containing either of the
  points b and c": the "a" is in roman type; the sense wants "whose centre is a" (the point).
- PDF 301: "(a + β + γ)/(z − c) P_{β′−1, γ+1}": Latin a where the line above has α.
- PDF 301: the integrand "(t − a)^{…}(z − a)^{γ+α+β′−1}(z − b)^{α+β+γ′−1}(t − z)^{…}":
  "(z − a)", "(z − b)" where (t − b), (t − c) are expected.
- PDF 304, Example 17: "(1 − uy) − β′ du", the −β′ set on the line instead of as an exponent.
- PDF 303, Example 6: "x(x − 1) d²y/dx² − {γ − (α + β + 1)x} dy/dx + αβy = 0": signs as
  printed.
- PDF 307, Example 27: denominator "δε1" (for δε . 1) as printed.
- PDF 295: Barnes' lemma is printed with a minus sign before 1/(2πi) (a short dash, clear
  of the fraction bar, zoomed at 900 dpi). Kept. **For a reviewer**, since it changes the
  mathematics.

## Worn or broken marks (sensible reading kept, with a comment in the file)

- PDF 298: V = … (t − b)^{α+β′+γ} …: the prime on β has not printed (a gap where it
  stands, 1200 dpi); supplied, as the next display and the integrand require. This changes
  the mathematics if wrong, so **for a reviewer**.
- PDF 298: the β heading the exponent of (t − a) in the final integral is worn and looks
  like a 3; read β.
- PDF 292: the punctuation after u_5 in the list of sets is a colon-like point; a comma kept.
- PDF 306: the minus in "x − α" (first bracket term of Ex. 25) is broken into two dashes.
- Specks: before e^z (PDF 287), before "this article" (PDF 302), before Γ(x + a) (PDF 306):
  not transcribed.

## Judgments

- Italic statements without a heading (PDF 294 "Thus an analytic function …"; PDF 297
  "We shall now shew …") are `theorem`s (standing rule). Statements whose italics begin
  inside a roman sentence (PDF 298 "Hence finally *any integral …*"; PDF 300 Riemann's
  theorem; PDF 302 "*between P and any two …*"; PDF 299 "*We are therefore led to
  expect …*") are kept as paragraphs with `em`.
- Barnes' lemma (PDF 295) is a `lemma` with no title, the section being titled "Barnes'
  lemma".
- Small type (PDF 295 paragraph and corollary, §§ 14·52, 14·53, 14·61, the paragraph "It must
  be observed" on PDF 297, the § 14·6 examples, the § 14·7 corollary and the two
  paragraphs after it, the Miscellaneous Examples) is marked only by comments, as in ch12/13.
- Footnotes printed on headings (§ 14·11 "value§", § 14·5 "function*") are hung on the
  first word of the section, per the conventions.
- The groups u_5–u_8, …, u_21–u_24, braced in the original, are each one `md` with
  `\left\{\begin{aligned}…\end{aligned}\right.`; u_1–u_4 (no brace) is an `md` of four rows.
- Example 1 of § 14·6 runs from PDF 298 to the end of "using § 12·41" on PDF 299 (the
  small type and the run of the argument say so); Example 2 follows.
- Cases display (PDF 293) written with `cases`.

## Conventions to add

- Every "less than or equal" of Chapter XIV is the slanted ⩽ (`\leqslant`).
- The small-type Greek α in this book is bold-looking and rounded, and at a glance is
  easily taken for Latin a; Latin a in the small type is lighter with a short upright stem.
  Examples 23–25 (PDF 306–307) set both letters in one statement.
- Greek ν occurs (Ch. XIV, Examples 19, 23, 25); Latin v also (Example 26).

## Display count

Displays were counted against the page as each page was written (PDF 293: 5; 294: 4;
296: 6; 297: 7; 298: 6; 299: 7, for instance); every formula set on its own line is an
`md`. Where the original sets consecutive lines as one aligned group, they are one `md`
with several `mrow`s (e.g. (z − b)^β, (z − c)^γ on PDF 300; the relations of Example 20 on
PDF 305). A reviewer comparing counts should count such groups once. The inline
formulas that begin a line but run on in the sentence (∫_C → 0 on PDF 293 and 295,
∫_C dV/dt dt = 0 on PDF 298, ∫_1^∞ … dt on PDF 299, the fraction in "By writing …" on PDF
291) are `m`, since the page sets them in the text line.
