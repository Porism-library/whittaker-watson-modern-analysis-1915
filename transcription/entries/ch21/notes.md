# Notes: ch21, Chapter XXI, The Theta functions

Printed pages 455–483, PDF 467–495. The file is `source/entries/ch21.ptx`. The chapter begins at
the top of PDF 467 and ends at the foot of PDF 495. Chapter XXII begins on a new page (PDF 496).

## What was done

- **Pass 1.** I read the OCR (`./scan pagetext`) for all 29 pages and viewed each page image
  once. The manifest is in `manifest.md`.
- **Pass 2.**
  - Prose was taken from the OCR and checked against the page images.
  - Every display, and all inline mathematics, was read from zooms at 250–800 dpi, saved in
    `zoom/`. The OCR of the mathematics was not used.
  - A page comment `<!-- page N (PDF M) -->` marks where each printed page begins.
  - Every numbered block and division has an `<!-- Original: ... -->` comment.
- **Structure** (following ch17):
  - Each printed article (21·1, 21·11, …, 21·9) is a flat `section`.
  - The examples inside sections are `example` blocks; the corollary of § 21·2 is a `corollary`.
  - The References are a `references` element. The Miscellaneous Examples (1–20) are an
    `exercises` element of `exercise` blocks.
  - Jacobi's formulae (i)–(iv) in § 21·22 are hand-tagged with `\tag{i}` etc., ids
    `ch21-eq-jacobi-i` … `-iv`, and referred to by `xref`s with the printed label.
  - The two tables (§ 21·11 Ex. 3; § 21·22) and the notation scheme of § 21·9 are `tabular`s.
- **Figure.** The one figure (§ 21·711, PDF 487; unnumbered, no caption) is cropped as
  `assets/ch21-figure-1.pdf/.svg` (crop checked). It sits in a `figure` with an empty caption and
  a `description`.
- **Small type.** Comments mark the passages the book sets in small type: the Notes, the examples
  in sections, the corollary, and the whole of §§ 21·22, 21·43, 21·71–21·73 and 21·9.
- **References to other entries** are written as printed, each followed by an
  `<!-- XREF: chN, § N·NN -->` comment. Chapter references ("Chapter x", "Chapter vi") are
  `xref`s to the chapter ids.
- **Pass 3.** `./scan validate` is clean, and every reference has its target.
- **Display count.** I counted the displays on every page against the scan, and they match
  (for example PDF 476: 8, PDF 478: 11, PDF 490: 10).

## Renumbered divisions

PreTeXt numbers the 25 sections 21.1–21.25 in sequence. Every reference inside the entry is an
`xref` carrying the printed label. Other entries that cite a section of Chapter XXI must link to
these ids:

| printed | PreTeXt | xml:id |
|---|---|---|
| § 21·1 | 21.1 | ch21-section-definition |
| § 21·11 | 21.2 | ch21-section-four-types |
| § 21·12 | 21.3 | ch21-section-zeros |
| § 21·2 | 21.4 | ch21-section-squares |
| § 21·21 | 21.5 | ch21-section-addition |
| § 21·22 | 21.6 | ch21-section-jacobi-fundamental |
| § 21·3 | 21.7 | ch21-section-products |
| § 21·4 | 21.8 | ch21-section-differential-equation |
| § 21·41 | 21.9 | ch21-section-zero-argument |
| § 21·42 | 21.10 | ch21-section-constant-g |
| § 21·43 | 21.11 | ch21-section-sigma |
| § 21·5 | 21.12 | ch21-section-elliptic-functions |
| § 21·51 | 21.13 | ch21-section-imaginary-transformation |
| § 21·52 | 21.14 | ch21-section-landen |
| § 21·6 | 21.15 | ch21-section-quotients |
| § 21·61 | 21.16 | ch21-section-sn |
| § 21·62 | 21.17 | ch21-section-earlier-notation |
| § 21·7 | 21.18 | ch21-section-inversion |
| § 21·71 | 21.19 | ch21-section-inversion-complex |
| § 21·711 | 21.20 | ch21-section-principal-solution |
| § 21·712 | 21.21 | ch21-section-values-on-contour |
| § 21·72 | 21.22 | ch21-section-periods-modulus |
| § 21·73 | 21.23 | ch21-section-weierstrass-inversion |
| § 21·8 | 21.24 | ch21-section-numerical |
| § 21·9 | 21.25 | ch21-section-notations |

Other targets:
- The examples inside sections are `ch21-example-<section-slug>-N`, for example
  `ch21-example-four-types-3` is "§ 21·11 example 3".
- The § 21·2 corollary is `ch21-corollary-squares`.
- The Miscellaneous Examples are `ch21-example-1` … `ch21-example-20`.

## Questions for a reviewer (they change the mathematics)

1. **PDF 479, § 21·5 Example, both displays: the exponent of ϑ₁′ in the last denominator.**
   - The printed digit is struck through in pencil, and a reader has written "2" after it
     (zooms p479d, p479e at 800 dpi).
   - Under the pencil, the printed digit looks like a **3**, and I kept `\vartheta_1'^3`.
   - Only 2 makes the formula homogeneous. If a clean copy shows 2, change both.
2. **PDF 486, § 21·71, definition of h(τ).** The line is faint, and no sign can be seen between
   f(τ) and g(τ) (zoom p486f).
   - I supplied −f(τ)/g(τ), which the relation f(τ+1) = h(τ) forces.
   - There is an UNREADABLE comment in the source. A person with a cleaner copy should confirm
     the solidus.

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- **PDF 473, footnote * of § 21·22:** "the signs of *w*, *x′*, *y′*, *z′*". The w has no prime
  (zoom p473d).
- **PDF 478, § 21·43:** "the product of § 21·4 for ϑ₁(z|τ)". The product is in § 21·3. The
  `xref` goes to § 21·4, as printed, and a comment says so.
- **PDF 484, § 21·61 Example 3:** ϑ₄ = 1 − 2q + 2q⁴ **+ 2q⁹ − …** (zoom p484e). § 21·11 gives
  − 2q⁹ +.
- **PDF 488, § 21·711:** the third fraction of the first "reduces to" line is 1/f(τ′), without
  "− c" (zoom p488g).
- **PDF 488, § 21·711:** "g₁(τ) → 1": g₁ is printed, although only g has been defined.

## Faint or broken marks kept at their sensible reading (each has a comment in the source)

- **PDF 469, § 21·11 Ex. 2, second row:** the closing parenthesis of Mϑ₃(z + ½πτ is not printed
  (zoom p469d). Supplied.
- **PDF 476, last display:** the lower limit of Σ reads "n − 1"; it is a broken "=" (zoom p476f).
  Read as n = 1.
- **PDF 478, § 21·43:** in "0 = η₁/ω₁ − ⅓(…)² + …φ″(0)/φ(0)" the fraction bars and part of
  the = are faint (zoom p478f). The bars in σ(z | ω₁, ω₂) and ϑ₁(ν | ω₂/ω₁) are faint too.
- **PDF 480:** the bars in Aϑᵣ(z | τ) are faint.
- **PDF 486:** the lower limit of the product in f(τ) reads "n − 1" (broken =). Read as n = 1.
- **PDF 491, the Note of § 21·8:** "0 933…" has lost its decimal point (zoom p491f). Read 0·933.
- **PDF 493, Misc. Ex. 10, last formula:** the minus of k′⁻¹ does not print; there is a gap where
  it should be (zoom p493h). Supplied; the product of the two formulas above it requires it.
- **Specks, not marks:** after "§ 21·62." (PDF 468), before "it" (PDF 484), and between "so"
  and "that" (PDF 487).

## Other judgments

- **ν, not v,** in § 21·43 (ν = ½πz/ω₁) and § 21·73 (ν = Az, ϑ(ν), "functions of ν and z").
  The glyph is the curved Greek ν (zooms p478nu, p489nu).
- **ε** in § 21·8 is the lunate epsilon, written `\epsilon` as conventions.md says. "An analytic
  function of ε⁴" (PDF 491): there is a reader's pencil mark over the exponent 4. The printed 4
  is kept.
- **≠:** the book's = with a vertical stroke (PDF 483 footnote; PDF 488; PDF 489; PDF 490
  footnote) is written `\neq`.
- **Slanted ⩽, ⩾** (PDF 468 |z| ⩽ A; PDF 487; PDF 488) are written `\leqslant`, `\geqslant`.
  These are the only ≤/≥ signs in the chapter.
- **The product dot** in the book (sin z . φ(z), q⁻¹e^… . q⁻¹e^…, 1 − c . h(τ), πi . τ(c)) is
  written `\,.\,`, as ch17 does. The raised dot in the exponents q^{1·2}, q^{2·3} of the § 21·2
  corollary is written `\cdot`.
- **Footnotes on headings** (§§ 21·22, 21·3, 21·61, 21·62) are hung on the first words of the
  section, with a comment, as conventions.md says.
- **The footnote on PDF 490 (§ 21·73)** sets one formula on a line of its own. A footnote can hold
  no display, so it is inline.
- **The footnote on "Fundamenta Nova\*"** in the References (PDF 492) cannot be a `fn` inside a
  `biblio`. It is the entry's `note`, with a comment.
- **The book's own "[Note. …]" paragraphs** are plain paragraphs. "Note" in small capitals is
  written in ordinary case.
- **Reader's marks not transcribed:** pencil ticks beside many examples; pencil on the y's of
  PDF 483–484; a pencil mark in the margin of PDF 471.
- **Chapter references:** "Chapter x" is `xref ch10` and "Chapter vi" is `xref ch6`. The page
  reference "example 17 of Chapter vi, p. 124" (PDF 480, footnote †) keeps the printed words, with
  an XREF comment to ch6 (Miscellaneous Example 17, page 124, PDF 136).

## Conventions to add

- **Decimal numbers inside mathematics** (0·9, 0·0432139, 1·854075, …) are written with a raised
  point, `0{\cdot}9`. conventions.md gives the text character · only for section numbers.
- **The product dot** of the book (a full stop between factors) is written `\,.\,`, as ch17 does.
- **A footnote on an entry in a chapter's References** becomes the `biblio`'s `<note><p>…</p></note>`.
