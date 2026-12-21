# Notes: ch13, Chapter XIII, The Zeta function of Riemann

PDF 271–286 (printed 259–274). The whole chapter, from its heading to the end of Miscellaneous Example 8, is in `source/entries/ch13.ptx`. `./scan validate` is clean: "validation: clean; references: every one has its target".

## What was done
- Pass 1: I read every close-up with the OCR text beside it and wrote `manifest.md`.
- Pass 2: I took the prose from the OCR and checked it against the close-ups. I read the mathematics from the close-ups, with zooms where it was dense. PDF 279 has only a partial close-up (`279-1.png` is cropped and there is no `279-2.png`), so I read the whole page from five 256-dpi strip zooms (`zoom/p279a`–`p279e`).
- Each printed page has a `<!-- page N (PDF M) -->` comment. Each section has an `<!-- Original: § 13·x -->` comment.
- Small type is marked with comments: the examples, the parenthesis in § 13·14, the proof in § 13·2 from "To prove this", and all of §§ 13·5 and 13·51.
- Footnote marks that are printed on headings (§ 13·11 "§", § 13·13 "*", § 13·15 "*", § 13·2 "*") are attached to the first word of the section, with a comment (conventions.md).
- Roman volume numbers are in plain lowercase ("Vol. ix.", "xxvii."), as in ch12; `<sc>` does not validate in these places.
- References into other chapters are written as printed, each followed by an `<!-- XREF: ... -->` comment. References inside the chapter are `xref`s with `text="custom"`.

## Glyph checks (a / α, relation signs), by page
- PDF 271: the line "where a is a constant ... 0 < a ⩽ 1" (zoom `z271a`) shows a Latin a (closed bowl with a stem) and a slanted ⩽.
- PDF 272–273: Latin a in "with regard to a, where φ_n(a)" (`z273a`). Every ⩾ in "σ ⩾ 1 + δ" is the slanted form.
- PDF 275: the two |q(x, y)| ⩽ … lines (`z275a`) use the slanted ⩽.
- PDF 280–281 (small type): Latin a in the |ζ(s, a)| displays (`z280a`–`d`). The relations on PDF 281 (`z281a`–`g`): every ⩽/⩾ is slanted, and "σ < 1 − δ" (below Riemann's relation) is a plain <. I could not get a zoom box onto the 13·51 lines lower on the page; the 2× close-up shows them clearly: "whenever σ ⩽ 1 − δ", "0 ⩽ σ ⩽ 1 − δ", and "|sin πa ζ_a(1 − s)| ⩽".
- PDF 282: the conditions (`z282a`): (δ ⩽ σ ⩽ 1 − δ), (−δ ⩽ σ < δ), (σ < −δ), (σ ⩽ δ), (−δ ⩽ σ ⩽ δ), and the τ(σ) line (`z282b`).
- PDF 283: "−π + δ ⩽ arg z ⩽ π − δ" (`z283d`) and "−n − ½ ⩽ σ ⩽ 3/2" (`z283e`).
- PDF 284–285: every |arg …| ⩽ π − δ is slanted; "0 < a ⩽ 1" occurs twice.
- PDF 286: "s < 1" and "|x| < 1" are plain < (`z286a`, `z286b`); "0 < a < 1, and s > 1" in Example 8 is plain.
- The book's upright ≦ never occurs in this chapter. Every ≤/≥ is the slanted form, written `\leqslant`/`\geqslant`.

## For a reviewer to check (judgments)
1. **PDF 282, "whether a is unity or not".** At 600 dpi (`z282d`) this letter looks rounder than the a's in the displays and could be α. The sense requires the constant a, so I wrote `a`, with a comment.
2. **Worn infinity signs** that look like a small "x". The sense requires ∞, so I wrote `\infty`, each with a comment:
   - PDF 275, footnote †, upper limit of the second integral
   - PDF 276, "since (Δ/a)∫₀^∞"
   - PDF 279, the last display's ∫₁^∞
   - PDF 281, Σ in ζ_a(1 − s)

   On PDF 281 the upper limits of the sums in the lines below that look the same and are also written as ∞, with no comment of their own.
3. **PDF 279, pencil mark.** A reader has written "/2" after the printed 1 in lim x^{½}ϖ(x) = 1. I transcribed the printed 1 and left the pencil out, with a comment.
4. **PDF 275, faint modulus bars.** In the second |q(x, y)| line, the outer bars round {sinh y|s|/(x + a)} are short, low strokes; I wrote `\left|\left\{…\right\}\right|`. The bars round y^{−1} and s are faint. PDF 274 (|e^{−az}(1 − e^{−z})^{−1}|) and PDF 280 (|t|^{−1}, |(a + n)^{−s}|) also have faint bars. I kept them all, with comments.
5. **PDF 283, a misplaced exponent.** The bound reads "K z^{−n−½} e^{−δ|t|τ(−n−½)} |t|": τ(−n−½) is set level with the exponent of e. The next page has e^{−δ|t|} |t|^{τ(−n−½)}. I kept it as printed, with a comment.
6. **The § 13·21 Corollary.** It is printed run-in ("Corollary." followed by the formula, centred on the same line). I set it as a `corollary` block holding a display.
7. **Italic statements set as `<em>`** (italic in the print): § 13·14 "Therefore if s is zero …" and "These equations give …"; § 13·3 "Therefore if σ ⩾ 1 + δ …" and "has no zeros at which …"; § 13·31 "Hence all the zeros …"; § 13·4 "Consequently, if σ > 2,"; § 13·5 "Hence ζ(s, a) = O(…) …", "But, when …, we have" and "and so".

## Looks wrong in the original (kept as printed; each one checked on a zoom)
- **PDF 279.** The integral is written "ds" instead of dx twice: in the first integral of the bracket after "Consequently, if σ > 2", and in the first line of the display after "Hence, when σ > 2". The page prints "ds" in both places.
- **PDF 279.** "ϖ(x) < e^{−πx} Σ_{n=0}^∞ e^{−mπx}": the summand has m while the index is n.
- **PDF 279.** "lim x^{½} ϖ(x) = 1": the true value is ½, which is what the reader's pencil says.
- **PDF 282.** In "the double series is absolutely convergent since Σ[a|z|/(n(a+n)) − log(1 − |z|/(a+n)) + |z|/(a+n)]", the last sign is printed "+" (`z282f`); the argument needs "−".
- **PDF 285, Misc. Examples 1 and 2.** These print "sin (arc tan 2y)" and "sin (arc tan y)", with no s before arc tan (`z285a`, `z285b`); compare Hermite's formula. Each has a comment.
- **PDF 273.** "the coefficient of z^{−s} in (−)^{s−1} e^{−az}/(1 − e^{−z})": the page prints (−)^{s−1} with no z (`z273b`). The statement is correct as printed, so it is not marked as a misprint.
- **PDF 276.** "since (Δ/a)∫₀^∞ (a² + y²)^{½Δ} y dy/(e^{2πy} − 1)": the factor Δ/a is printed so, although the bound before it has a factor (y/a) cosh(½πΔ).
- **PDF 283.** "τ(σ) is the function defined in § 13·51": τ is introduced on PDF 282, which is still in § 13·51, so the reference is consistent.

## Renumbered divisions
All the printed sections are PreTeXt sections, numbered 13.1, 13.2, … in sequence:

| printed label | PreTeXt number | xml:id |
|---|---|---|
| 13·1 | 13.1 | ch13-section-definition |
| 13·11 | 13.2 | ch13-section-generalised |
| 13·12 | 13.3 | ch13-section-infinite-integral |
| 13·13 | 13.4 | ch13-section-contour-integral |
| 13·14 | 13.5 | ch13-section-special-values |
| 13·15 | 13.6 | ch13-section-hurwitz-formula |
| 13·151 | 13.7 | ch13-section-riemann-relation |
| 13·2 | 13.8 | ch13-section-hermite-formula |
| 13·21 | 13.9 | ch13-section-hermite-deductions |
| 13·3 | 13.10 | ch13-section-euler-product |
| 13·31 | 13.11 | ch13-section-riemann-hypothesis |
| 13·4 | 13.12 | ch13-section-riemann-integral |
| 13·5 | 13.13 | ch13-section-inequalities-positive |
| 13·51 | 13.14 | ch13-section-inequalities-negative |
| 13·6 | 13.15 | ch13-section-asymptotic-expansion |

The examples of §§ 13·13 and 13·151 are ch13-example-contour-integral-N and ch13-example-riemann-relation-N. The Miscellaneous Examples are ch13-example-1 to ch13-example-8.

ch12 (§ 12·33, PDF 259) refers to "Chapter xiii" with an XREF comment. That can now become an `xref` to `ch13`.

## Conventions to add
- **"arc tan"** is written `\operatorname{arc\,tan}`. This matches ch12's `\operatorname{arc\,cot}`; other entries use `\arctan`, so the book should fix one choice.
- **Riemann's ϖ(x)** (PDF 279–280) is written `\varpi`.
- **Roman volume numbers in small capitals** are written as plain lowercase text, as ch12 does, because `<sc>` does not validate inside `fn`, `p` and `biblio`.

## Outgoing references (XREF comments)
- §§ 2·33, 3·34 (PDF 271)
- §§ 12·22, 12·14, 12·32, 12·33, 12·1 example 3, and Chapter xii example 48
- §§ 7·2, 4·7, 4·431 (I), 4·43, 4·44 corollary, 5·5, 5·31, 5·32
- Chapter vii example 7 (p. 145) and Chapter vi example 17 (p. 124)

## Not done
I did not build HTML or PDF, as the job says; the worker and the reviewer do that. The chapter has no figures.
