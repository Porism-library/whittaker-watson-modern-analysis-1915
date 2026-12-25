# Notes: ch4, Chapter IV, The theory of Riemann integration

PDF 73–93, printed pages 61–81. File: `source/entries/ch4.ptx`.

## What was done

- I read the skill, `scans.md`, `pitfalls.md`, `identifiers.md`, `block-classes.md`, the
  conventions file, and the finished ch10 and ch11 entries and their reviews, so that the
  markup matches theirs. Every printed section is a `section`. Examples are `example`. The
  Miscellaneous Examples are `exercises`. The References are raw `biblio`. "Note." paragraphs
  are `note`. XREF comments follow ch10's form.
- I took the prose from `./scan pagetext` and checked it against the page images. I read the
  mathematics from about 130 zooms (in `zoom/`, named `p73a` … `p93t`), at 600 dpi wherever a
  sign, a letter or a bar was in doubt.
- `./scan validate`: clean, and every reference has its target. I added no macros to `main.ptx`.
- **Displays** on each page, counted against the file: 73: 2, 74: 5, 75: 3, 76: 11, 77: 10, 78: 6,
  79: 5 (+1 inside footnote †), 80: 5, 81: 9, 82: 5, 83: 2, 84: 3, 85: 3, 86: 7, 87: 2, 88: 8
  (+1 inside footnote ‡), 89: 6, 90: 4, 91: 8, 92: 8, 93: 5.
  - A display inside a footnote is written inline with `\displaystyle`, since `fn` allows no
    `md`; a comment marks the one on PDF 79.
  - A formula set on the same line as "Example N." (PDF 74 Ex. 1; PDF 85 § 4·431 (IV)) is inline.
  - So are the items of the "Examples" lists of § 4·5 (PDF 87), each followed by words on its line.
- **Footnotes:** 29 on the pages, 29 in the file. Marks printed on section headings (§§ 4·11, 4·12,
  4·431, 4·6) hang on the first words of the section, with a comment, as the conventions say.
- **Small type** (all of §§ 4·14 and 4·51, the proofs after § 4·13, § 4·3 and § 4·43 (II)/(IV),
  § 4·431 (II)/(III), and the corollaries and notes) is marked by comments.
- **Lines broken for width** (a typographic change): the long chain in Chartier's test (PDF 84),
  the "Now" display on PDF 88, and the theorem display of § 4·51 (two lines, as printed).

## Renumbered divisions

The printed sections are flat PreTeXt sections, numbered in sequence. Every reference to them in
this entry is an `xref` with `text="custom"` and the printed label.

| printed | PreTeXt | xml:id |
|---|---|---|
| § 4·1 | 4.1 | ch4-section-concept |
| § 4·11 | 4.2 | ch4-section-upper-lower |
| § 4·12 | 4.3 | ch4-section-riemann-condition |
| § 4·13 | 4.4 | ch4-section-general-theorem |
| § 4·14 | 4.5 | ch4-section-mean-value |
| § 4·2 | 4.6 | ch4-section-differentiation |
| § 4·3 | 4.7 | ch4-section-double-integrals |
| § 4·4 | 4.8 | ch4-section-infinite-integrals |
| § 4·41 | 4.9 | ch4-section-continuous-functions |
| § 4·42 | 4.10 | ch4-section-uniformity |
| § 4·43 | 4.11 | ch4-section-convergence-tests |
| § 4·431 | 4.12 | ch4-section-uniformity-tests |
| § 4·44 | 4.13 | ch4-section-uniform-theorems |
| § 4·5 | 4.14 | ch4-section-improper-integrals |
| § 4·51 | 4.15 | ch4-section-inversion |
| § 4·6 | 4.16 | ch4-section-complex-integration |
| § 4·61 | 4.17 | ch4-section-fundamental-theorem |
| § 4·62 | 4.18 | ch4-section-upper-limit |
| § 4·7 | 4.19 | ch4-section-infinite-series |

Targets that other entries may cite:
- § 4·13 examples 1–6: `ch4-example-general-1` … `-6`.
- § 4·2 examples: `ch4-example-differentiation-1`, `-2`.
- § 4·44 (I), (II): `ch4-theorem-uniform-continuity`, `ch4-theorem-uniform-integration`.
- § 4·44 corollary: `ch4-corollary-uniform-differentiation`.
- § 4·3 corollary: `ch4-corollary-double-integrals`.
- § 4·5 example (2): `ch4-example-improper-2`, a `p`.
- § 4·51 Dirichlet's formula: `ch4-corollary-dirichlet-formula`.

## Open questions for a reviewer (these change the mathematics)

1. **PDF 93, Misc. Ex. 2: a or α.**
   - The letter of "If a be real" and of "a continuous function of a" is the heavy, squat
     small-type form (zoom p93f). It has the same shape as the α of Ex. 4 ("values of α", e^{iα};
     p93k, p93l).
   - The letter in the display cos(ax) is printed lighter and looks more like the Latin a (p93g).
   - I wrote α throughout, so that the example uses one letter, and left a comment. If a reviewer
     reads them all as Latin a, change the three to `a`.
2. **PDF 93, Misc. Ex. 3 and Ex. 4.** Ex. 3: Latin a. The display ∫x sin(x³ − ax)dx is clearly
   the thin Latin a with a stem (p93h). The bracketed hint looks heavier, but its whole line is
   inked darker, "3 ∫" included, so I read a there too. Ex. 4: α (see 1).
3. **PDF 84–85, § 4·431 (II), (III), (IV): α in the small type.**
   - "sin αx", "where α is real", the uniformity "when α ⩾ δ > 0", the Example
     ∫₁^∞{∫₀^α sin(β²x³)dβ}dx and its hint, χ(x, α), and (IV) "sin αx", α = ±1 all have the
     heavy small-type α (p84f, p85a–d). The faintly printed line "So |∫ sin ax/x dx| < ε whenever
     |ax′| ⩾ Y; if |a| ⩾ δ" looks lighter (p84j).
   - I wrote α throughout, since it is one variable, and the lower limits a as Latin.
4. **PDF 76, § 4·13 Example 1.** The sign under "lim" has the shape of an italic x, "n → x"
   (zoom p76g, 600 dpi). I read it as a broken ∞ (n → ∞), which the limit requires, with a
   comment; ch10's review settled a broken ∞ the same way.
5. **PDF 85, § 4·44 (I), the long display.** Several modulus bars are faint or not visible
   (p85g, p85h). The OCR also read bars round the last two integrals. I supplied the bars where
   the inequality needs them: |∫∫ − ∫| ⩽ |∫ₐ^X{…}dx| + |∫_X^∞ f(x, α′)dx| + |∫_X^∞ f(x, α)dx|.
   In "whenever |α − α′ < δ" the closing bar is not visible; supplied. Both have comments.
6. **PDF 84, the last display of § 4·431 (II).** "∫ sin αx/x dx < ε" shows no bars in the faint
   print, though the spacing leaves room for them (p84m). The same expression on the line above
   has faint bars. Supplied, with a comment. Likewise the opening bar of |α| on that line.

## What looks wrong in the original (kept as printed; each confirmed on a zoom)

- **PDF 75, § 4·12 Example 2.** "when x′ − x | < δ": the opening modulus bar is not printed
  (p75d, 600 dpi). The x′ − x is clear, so this is not faint print.
- **PDF 77, § 4·14 (I).** "F(b) − F(a) = (b − a) F″(ξ)": two primes (p77g, 600 dpi). The line
  above defines F′(x).
- **PDF 80, § 4·3.** "Then S_{n,ν} > s_{n,ν}": a strict > (p80e), where § 4·11 has ⩾.
- **PDF 82, § 4·41.** "S_n = ∫ₐ^{a+n} f(x)," has no dx (p82e, 600 dpi).
- **PDF 88, § 4·51.** In the second line of the |∫I₁dx| chain, ∫₀¹ x₁^{λ−1}(1 − x₁)^{ν−1} dx ends
  in dx, not dx₁.
- **PDF 93, Misc. Ex. 10.** The integrals print upper limits ∞ and no lower limits; kept.

## Faint or broken marks (kept at the sensible reading, with a comment; not questions)

- PDF 74: the s of "the type s′_{n′}" is printed heavier than the others.
- PDF 76: a stray mark in "sin (s − 1)⁝δ".
- PDF 78: the U of "U ⩾ ∫ f φ dx ⩾ L" is worn to a C-like shape.
- PDF 87: a speck before δ under the first "lim".
- PDF 89: a speck "y, ,we" in the Corollary.
- PDF 93, Misc. Ex. 1: the minus of exp(−x⁶ sin² x) has a tick under it.

## Glyph checks

- **⩽ / ⩾.** Every ≤ / ≥ in the chapter is the slanted form, written `\leqslant` / `\geqslant`.
  Checked at 300–600 dpi on PDF 73, 74, 75, 77, 80 (a ⩽ x ⩽ b, α ⩽ y ⩽ β), 82, 86 (A ⩽ α ⩽ B),
  88 and 91 (n ⩾ r). No upright ≦ was seen.
- **a / α.**
  - In the normal type, the parameter of §§ 4·2, 4·42, 4·431 (I) and 4·44 is the round α, unlike
    the Latin a of the limits.
  - In the small type, the conventions' heavy squat α is found in § 4·2 Ex. 1–2 and its
    footnotes, the inner limits of § 4·3's proof, § 4·431 (II)–(IV), the § 4·44 corollary, and
    Misc. Ex. 2, 4 and 10. In Ex. 10 α stands beside β and λ.
  - Latin a: § 4·4 Examples (1)–(2), § 4·5 Example (3) (x^{a−1}, a thin a with a stem, p87e),
    § 4·43 Example 2 (x³ − ax), Misc. Ex. 3, 8 and 11.
- **κ** (PDF 76, § 4·13 Ex. 2): a_κ, δ_κ, ε_κ. An x-height letter with no ascender (p76h), so
  `\kappa`. It is flagged here as the k/κ convention asks; the shape is plain.
- **Υ, Λ** (PDF 81): the bounds Υ_m, Λ_m are the Greek capitals Upsilon and Lambda.
- **φ** written `\phi` (the book's closed form with a vertical stroke).
- **1/6** (PDF 83, Dirichlet's note): ∫ₙ^{n+1} f(x)dx = ⅙(n + 1)⁻². The denominator is tiny. The
  computation gives h³/6 times (n + 1)⁴ = ⅙(n + 1)⁻², which agrees with the glyph (p83d).

## Judgments

- **Theorems without a heading.** The italic statements of § 4·12, § 4·44 (I) and (II), and § 4·51
  are `theorem` blocks. So is the sentence of § 4·2, whose conditions are italic. Their proofs,
  which have no "Proof" heading, are plain paragraphs after them.
  - PreTeXt prints "Theorem 4.n" and sets the whole statement in italics, including the roman
    opening of § 4·2.
  - The labels "(I)", "(II)" of § 4·44 are kept as text at the start of each statement, and
    "§ 4·44 (I)" is an xref to theorem (I).
- **Lettered tests.** (I)–(IV) of §§ 4·14, 4·43 and 4·431 are ordinary paragraphs that open with
  the label and the italic name, as printed. They are not blocks.
- **The Notes.** "Note." in small capitals (PDF 75, 83, 89) is `note`, and PreTeXt supplies the
  heading. The bracketed notes keep their brackets.
- **Examples headed "Examples."** with items (1), (2), (3) (§§ 4·4, 4·5, 4·6) are one `example`
  each, with the item labels as text.
- **Footnote † on PDF 88** cites "§ 4·5 example 2". The xref goes to item (2) of the § 4·5
  examples, a `p` with `xml:id` `ch4-example-improper-2`, and its link text is "example 2".
- **Small capitals** in roman numerals of citations (Chapter iv, t. vii) and in the References'
  names are set as plain lower case and ordinary case. PreTeXt allows no `sc` inside `fn`, and
  ch10 and ch11 did the same.
- **"Chapter II"** (PDF 82) is an xref to `ch2`, with the printed numeral as its text.

## Conventions to add

- **"arc sin", "arc tan".** Written `\operatorname{arc\,sin}` and `\operatorname{arc\,tan}`, the
  form most entries use. Others use `\arcsin`, `\arctan`, so the book is not yet uniform.
- **Upper and lower integrals** (§ 4·11): `\overline{\int}_a^b`, `\underline{\int}_a^b`.
- **Bounds with a bar under or over** (S̲_n, s̄_n, b̲, b̄): `\underline{S}_n`, `\bar{s}_n`.
- **A vinculum** (arc tan(n+1 sin x²) with a bar over n+1, PDF 92): `\overline{n + 1}`.
