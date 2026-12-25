# Notes: Chapter XVIII, The equations of mathematical physics (ch18)

Printed pages 379–396, PDF 391–408. The chapter runs from its heading at the top of PDF 391
to the foot of PDF 408; Chapter XIX starts on a fresh page (PDF 409).

## What was done

- Pass 1: read every page image with the OCR text beside it. The manifest is in `manifest.md`.
- Pass 2: wrote `source/entries/ch18.ptx`. I took the prose from the OCR and checked it against
  the page images, and read all the mathematics from the images, with zooms (300–900 dpi) in
  `zoom/` wherever a display was dense or a glyph was in doubt. The structure follows ch17: each
  printed § is a flat `section`, examples inside sections are `example`, "References" is a
  `references` of raw `biblio`, and "Miscellaneous Examples" is an `exercises` with one `exercise`
  per example. Each section has an `Original` comment, and each printed page starts with a page
  comment.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count, checked page by page against the scan: 391:1, 392:4, 393:5, 394:4, 395:7,
  396:8, 397:6, 398:6, 399:6, 400:9, 401:7, 402:6, 403:5, 404:5, 405:8, 406:11 (+1 in a
  footnote, see below), 407:12, 408:4.
- No equation in the chapter carries a printed number. There are no figures, and no macros
  were added.

## Renumbered divisions

PreTeXt numbers the chapter's sections in sequence, so the printed decimal labels are lost.
Every reference to a section inside the chapter is an `xref` that carries the printed label.

| printed | PreTeXt | xml:id |
|---|---|---|
| § 18·1 | 18.1 | ch18-section-differential-equations |
| § 18·2 | 18.2 | ch18-section-boundary-conditions |
| § 18·3 | 18.3 | ch18-section-general-solution-laplace |
| § 18·31 | 18.4 | ch18-section-legendre-solutions |
| § 18·4 | 18.5 | ch18-section-sphere-boundary |
| § 18·5 | 18.6 | ch18-section-bessel-solutions |
| § 18·51 | 18.7 | ch18-section-membrane |
| § 18·6 | 18.8 | ch18-section-general-solution-wave |
| § 18·61 | 18.9 | ch18-section-wave-bessel |
| § 18·611 | 18.10 | ch18-section-physical-problem |

Miscellaneous examples 1–22 are `ch18-example-1` … `ch18-example-22`.

## References to other entries

- These are written as printed, each followed by an `XREF` comment: ch3 §§ 3·7, 3·73; ch4 § 4·7;
  ch9 § 9·12; ch15 §§ 15·11, 15·14, 15·51, 15·61, 15·7; ch15 example 23 and "p. 326" (PDF 399);
  ch17 § 17·3 example 3, § 17·3 corollary, § 17·24.
- These are `xref`s, because the ids already exist in ch17.ptx: § 17·1 example 3
  (`ch17-section-bessel-coefficients`, `ch17-example-bessel-coefficients-3`, PDF 401) and
  § 17·9 (`ch17-section-tabulation`, PDF 401). "Chapter xv" (PDF 399) is an `xref` to `ch15`.

## Looks wrong in the original (kept as printed)

- PDF 405, Misc. Ex. 7: in the second line of the expansion the terms read `r P_1(cos θ)` and
  `r² P_2(cos θ)`, where the first line has `P_{n+1}` and `P_{n+2}` (zoom p405e, 600 dpi). Kept.
- PDF 405, Misc. Ex. 7: "Obtain a similar expansion for r′ⁿ P_n′(cos θ)": the prime stands on
  P_n and the argument is cos θ (zoom p405h). Kept.
- PDF 407, Misc. Ex. 20: in the Riemann P-symbol the first entries of the middle and bottom
  rows are printed as a thin Latin `a`, `a′`. At 900 dpi (zooms p407g–i) they are identical to
  the `a` of the top row and unlike the heavy α of the exponents `l^{-α} λ^{-α′}`, although the
  exponents call for α, α′ there. Kept as `a`, `a′`. **A reviewer should decide whether the
  print really shows a misprint here.**
- PDF 392, (IV): "a particular case of the preceding equation (II)". Printed (II), and kept.

## Faint or worn marks (sensible reading, with a comment)

- PDF 400, the three-line display in § 18·5: the minus sign of the first integral's lower limit
  −π is faint. In the 2nd and 3rd lines the `v` of the exponent `cos v` is worn and looks like
  `r` (zoom p400d, 600 dpi). I read it as v, the variable of integration, and say so in a
  comment.
- PDF 398, the multiplier `P_n^m(cos θ) cos/sin mφ`: there may be a speck between the stacked
  cos and sin. It is ignored.

## Judgments for a reviewer

- **α in Misc. Ex. 12 (PDF 406)**: "the points α, γ", "αP̂γ = ω", "log(Pα/Pγ) = σ". The letter
  is squat and as heavy as the γ beside it, and unlike the thin `a` of "a² + ε" in Ex. 14
  (zoom p406f). Following the conventions' rule for small-type α, I wrote `\alpha`.
- **χ (PDF 399–400)**: χ_n(θ′, φ′) in the Note to § 18·4 has a stroke that crosses and descends
  below the line, so it is Greek chi; I wrote `\chi`. The conventions say "if an entry meets
  one, ask a reviewer".
- **ψ (PDF 397, 402–403)**: the open-topped trident glyph is read as `\psi`.
- **a in Ex. 3 of § 18·3 (PDF 396)**: thin, with a stem, so Latin a.
- **Small type**: § 18·51 and § 18·611 are entirely in small type, as are the explanatory
  paragraphs in § 18·1, the closing remarks and Notes of §§ 18·3, 18·31 and 18·4, "Physically
  this means …" in § 18·61, all the examples and the Miscellaneous Examples. This is marked
  only by comments, as in ch17.
- **Italic statements** (§ 18·31, § 18·5, § 18·6, § 18·61, the "drum" sentence of § 18·51) are
  `<em>`, as ch17 does. They are not theorem blocks, because they run on inside the argument.
- **Items (I)–(V) and (i)–(vi)** in § 18·1 are separate paragraphs with the label as text, as
  the conventions direct.
- **Footnotes on headings**: † of § 18·3 and * of § 18·51 are hung on the first words of the
  section, with a comment. The marks printed after the example numbers "10*" and "21*" are hung
  on the first word of those examples.
- **Display inside a footnote** (PDF 406, the footnote to Misc. Ex. 10): PreTeXt allows no `md`
  inside `fn`, so Lamé's equation, which the footnote sets on a line of its own, is an inline
  `\displaystyle` formula. A comment says so.
- **"is V = …" (PDF 402)**: the italic "is" printed at the left of the display line is written
  as text before the display.
- **"z ≠ 0" (PDF 408, Ex. 22)**: printed with the old sign =|=, set as `\neq` (skill: scans.md).
- **Stacked "cos/sin"** choices (PDF 398, 401, 403, 404, 408) are written
  `\genfrac{}{}{0pt}{}{\cos}{\sin}`.
- **"arc sinh"** (PDF 407, Ex. 17) is written `\operatorname{arc\,sinh}`.
- **"Note."** is printed in small capitals and written in ordinary case. Small capitals in the
  references' author names are not kept either.
- **"electro-statics"** (PDF 391) is hyphenated at a line end and joined as "electrostatics",
  following "electrostatic" on the same line. "electro-magnetic" (PDF 392) is hyphenated
  mid-line, so it is kept.

## Conventions to add

- `\chi` for χ, as on PDF 399–400 (a stroke that descends and crosses).
- Stacked alternatives "cos over sin" before an argument: `\genfrac{}{}{0pt}{}{\cos}{\sin}`.
- =|= (old not-equal): `\neq`.
- A display in a footnote becomes an inline `\displaystyle` formula, with a comment.

## Unreadable

None.
