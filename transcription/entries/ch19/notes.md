# Notes: Chapter XIX, Mathieu functions (ch19)

PDF 409–433, printed pp. 397–421. File: `source/entries/ch19.ptx`.

## What was done

- I read the skill (SKILL.md, scans.md, pitfalls.md, identifiers.md, block-classes.md), the
  conventions and the survey. Manifest: `manifest.md`.
- I took the prose from `./scan pagetext` and checked it against each page image. I read
  the mathematics from the page images, with zooms (300–900 dpi) on every dense display and
  footnote, and every small fraction (PDF 415, 416, 420, 421, 423–433). The zooms are in `zoom/`.
- I added two macros to `source/main.ptx`: `\cosec`, `\cosech`.
- `./scan validate`: clean, and every reference has its target.
- There are no figures.

## Structure decisions (please check)

- § 19·N is a `section` and § 19·NM is a `subsection`. Text before the first subsection
  (including the examples of § 19·3 and § 19·4) is in an `introduction`.
- **Renumbered divisions.** PreTeXt numbers the sections 19.1–19.8, matching print. The
  subsections become 19.N.M where print has 19·NM:
  19·11→19.1.1 (ch19-sec-19-11), 19·12→19.1.2 (ch19-sec-19-12), 19·21→19.2.1,
  19·22→19.2.2, 19·31→19.3.1, 19·41→19.4.1, 19·42→19.4.2, 19·51→19.5.1, 19·52→19.5.2,
  19·53→19.5.3, 19·61→19.6.1. The ids are always `ch19-sec-19-NM`. Every internal
  reference is an `xref` with `text="custom"` that keeps the printed "§ 19·NM".
- References and Miscellaneous Examples are a `references` division and an `exercises`
  division, in the printed order. PreTeXt will number these divisions and their items itself.
- **Italic theorem statements without heading** are marked up as `theorem` (reviewers'
  rule), each with a comment:
  - § 19·21 (PDF 412), "It will now be shewn that, ... then G(η) satisfies ...". The
    whole sentence is in the statement. In print only the part from "then" is italic.
  - § 19·4 (PDF 418), "Hence the differential equation has a particular solution ...".
  - § 19·42 (PDF 421), "The roots of Hill's determinantal equation are therefore ...".
  - § 19·6 (PDF 425), "It will now be shewn that ce_N ... sufficiently small*". The
    footnote calls it "this theorem".

  Shorter italic clauses inside running sentences are left as `<em>`: PDF 411 "both of
  these equations ...", PDF 414 "But if φ(θ) be a periodic function ...", PDF 418
  "Consequently F(z+2π) = kF(z) ...", PDF 423 "and so ... will be unaffected ..." and "it
  must be an integral function of ζ". A reviewer may want some of these as blocks too.
- Footnote marks printed on headings (§ 19·21 *, PDF 412; § 19·7 †, PDF 429) are hung on
  the first words of the division, with a comment.

## Conventions to add

- **Small type**: passages in small type (remarks, bracketed notes, all of §§ 19·61 and
  19·7) stay as ordinary paragraphs. A comment `<!-- small type -->` marks each one, or
  the whole division. Examples are not marked, since they are always small type.
- **Small-capital roman numerals** (volume numbers, "Chapters xiv and xvi") are written
  in lower case: `xiii.`, `xvi`.
- **Decimal point in numbers** (PDF 430, `0·01`, `1·124,841,4`) is written in math as
  `0{\cdot}01`, `1{\cdot}124{,}841{,}4`.
- **Multiplication point** printed low or medial between numbers or factors (`2⁷.29`,
  `√(32q) . cos z`, `Δ(0) . sin²`, `(2q)ⁿ . N!`, `3² . (r+2)!`) is written `\cdot`.
- **Mathieu functions** are written `\mathit{ce}_n(z, q)`, `\mathit{se}_n(z, q)` and `\mathit{in}_0`.
- **Page ranges** in references, printed with a dash (`pp. 137–203`, `pp. 214—224`), are
  written with `<ndash/>`.
- **Determinants printed with commas** between the entries keep the commas inside a `vmatrix`.

## Letters settled by shape (please check)

- **α in §§ 19·6 and 19·61** (PDF 426–428). In § 19·6 (normal type) the coefficients are
  clearly α_m. In the small type of § 19·61 the same coefficients, α_{n+1}, α_{n,r}, and
  α₁ in "(I) α₁ = 8p", are a squat, heavy letter beside β_{n,r}. Following the
  conventions file (a small-type letter beside β is α) and the 600-dpi zoom on PDF 427,
  they are written α.
- In § 19·7 and § 19·8, a₃, a₅, …, b₃, … and a₁, a₂, a_r are Latin (paired with b, and
  the shape matches italic a). The parameter a is Latin throughout.
- **ν in Misc. Ex. 3** (PDF 431): the function ν(s) in u = ∫e^{λzs}ν(s)ds has the curved
  left stroke of ν, not the pointed v of § 19·8 (PDF 430, "v = 1 + (a₁/ξ) + …"). It is
  written `\nu`. Please confirm.
- Ψ (capital psi) on PDF 429 and Λ (capital lambda) on PDF 430 were read as Greek
  capitals from the zoom.
- λ (the integral-equation parameter) is the upright-looking Greek λ throughout.
- **ϑ in Misc. Ex. 13** (PDF 433, "ϑ denotes z d/dz") is the curly theta: `\vartheta`.
- Inequalities: ξ ⩾ 0, −π < η ⩽ π (PDF 410), n ⩾ 1 and r ⩽ ½N (PDF 427–428) are all the
  slanted forms (`\geqslant`, `\leqslant`). "≠" is the stroked equals sign (`\neq`).

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 423, § 19·52: "The integral function F(z) ≡ Ay₁₀² + By₁₁²". The letter is the flat
  z, where F(ζ) is meant. Kept as F(z), with a comment.
- PDF 427, § 19·6: the last line of the first display has Σ_{m=0}^{n−1} U_{m−1}(z). Kept,
  with a comment.
- PDF 430, § 19·8: the recurrence formula 2i(r+1)a_{r+1} = {¼ − M² + k² + r(r+1)} + …
  has no factor a_r after the brace. Kept, with a comment.
- PDF 433, Misc. Ex. 12: the numerator of the first series is printed "2m". Kept, with a comment.
- PDF 428, § 19·61: in Δ_r the first row reads 1, w_{r+1}, 0, 0, … and the second
  w_{r+2}, 1, w_{r+2}, 0, …. Kept as printed. Not flagged as an error.

## Faint marks (sensible reading kept)

- PDF 409: a speck after "the" in "with the discussion" (the OCR read "the,"). No comma written.
- PDF 413: the last dθ of the first line of the long display is worn. Read as dθ.

## References to other entries (all as printed text + XREF comment)

ch2 §§ 2·7, 2·8, 2·81, 2·82 (and "the example" of 2·82); ch3 § 3·34; ch5 §§ 5·3, 5·31,
5·63; ch7 § 7·31; ch9 §§ 9·11, 9·6–9·632; ch10 §§ 10·2, 10·21; ch11 §§ 11·23, 11·61;
ch17 § 17·5; ch18 § 18·3; ch20 § 20·1. The page reference "see p. 394, footnote" (PDF 410)
points to the footnote of ch18's Miscellaneous Examples (page 394, PDF 406) and has an
XREF comment. "Chapters xiv and xvi" and "Chapter xvi" are `xref`s to ch14 and ch16.

## Internal page reference

PDF 416, footnote: "example 4 at the end of the chapter (p. 420)". Both "example 4" and
"p. 420" are `xref`s to ch19-misc-4.
