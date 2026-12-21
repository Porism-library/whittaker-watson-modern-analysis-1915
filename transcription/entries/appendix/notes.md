# Notes: Appendix. The elementary transcendental functions

Printed pages 529-540, PDF 541-552. File: `source/entries/appendix.ptx`.

## What was done

- Pass 1: read the OCR text of PDF 541-552 next to the page images; manifest in
  `manifest.md`. The entry runs from the heading on PDF 541 to the foot of PDF 552.
  PDF 541 is a chapter-opening page (no folio; signature "W. M. A." and "34" left out).
- Close-ups: on 543, 545, 547, 549 and 550 the close-up was only a thin strip of the
  left margin, so those pages were read from `./scan zoom` bands at 250-256 dpi (files
  `zoom/p543a`-`p550e`), with 300-1000 dpi zooms for the glyph checks.
- Pass 2: the whole entry written. Prose from the OCR checked against the image; all
  mathematics from the images.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No macros added to `main.ptx`. No figures.

## Glyph checks (lines that settled each page)

- **a / α.** Every a in the entry is the Latin italic a. Zoomed at 800-1000 dpi on
  PDF 544 ("in which a₁ and a₂ are typical members", `zoom/h544`), 545 ("If, then, a be
  any positive number", `h545`), 548 ("where a and β are real", `h548`; also
  "exp a . exp iβ = 1", `g548c`) and 552 ("(a cos θ ⩽ x ⩽ a)", `h552`). They all have
  the same closed bowl with a hooked stem, and none has α's open bowl with crossed tails.
  **Check this:** on PDF 548 the author writes γ = a + iβ, with a Latin a beside the Greek
  β, where α might be expected. The page shows a, so a is written. On PDF 541-543, 546,
  547 and 549-551 the letter a occurs only as the real variable of Log(1+a) (546, 551) or
  not at all, and it has the same shape as on 545.
- **⩽ / ⩾.** Every one in the entry is the slanted form with a single bar
  (`\leqslant`, `\geqslant`). No upright ≦ was found. Zoomed at 600 dpi: 543
  "|z| ⩽ R" (`r543`); 544 "exp x ⩾ 1", "x ⩾ 0", "x ⩽ 0" (`s544`, `s544b`); 545
  "e^{a₂} − e^{a₁} ⩾ |X′ − X|" (`r545b`); 546 "|Rₙ| ⩽ ∫" (`s546`); 548 "0 ⩽ x ⩽ 2"
  (`s548`), "0 < x ⩽ 2" and "sin x ⩾ ⅓x" (`u548`, `u548b`); 549 "−π ⩽ 2mπ − β < π"
  (`r549`); 550 "0 ⩽ x₁ ⩽ ½π" (`r550b`); 551 "x₀x₁ ⩾ ½x₀²" (`s551`); 552 (`h552`).
- **≡.** PDF 548, "cos²β + sin²β ≡ 1" has three bars (`s548b`). Written `\equiv` in both
  places.
- **≠** (= with a stroke) on 545 "X′ (≠ X)" (`r545b`), 550 "λ ≠ −1" (`r550`), 551
  "x₀ ≠ 0" (`s551b`). Written `\neq`.
- **ε** is the lunate epsilon (545, 550, 551) → `\epsilon`. **θ** is the closed oval
  (550-552) → `\theta`. **ζ** (543, 546, 551) and **ξ** (551, "ζ = ξ + iη, where ξ and
  η are real") were told apart by shape: ξ has the stacked curls. **φ** on 550 → `\phi`.

## Renumbered divisions

The appendix's printed sections become flat `section`s, which PreTeXt numbers 1-20
inside the appendix (shown as A.1 ... A.20 or similar, depending on the appendix's
lettering). Every reference to them inside the entry is an `xref` with the printed
label as custom text.

| printed | PreTeXt number | xml:id |
|---|---|---|
| A·1 | 1 | appendix-section-results-assumed |
| A·11 | 2 | appendix-section-summary |
| A·12 | 3 | appendix-section-logical-order |
| A·2 | 4 | appendix-section-exponential-function |
| A·21 | 5 | appendix-section-addition-theorem-exp |
| A·22 | 6 | appendix-section-properties-exp |
| A·3 | 7 | appendix-section-logarithms-positive |
| A·31 | 8 | appendix-section-continuity-logarithm |
| A·32 | 9 | appendix-section-differentiation-logarithm |
| A·33 | 10 | appendix-section-expansion-logarithm |
| A·4 | 11 | appendix-section-sine-cosine |
| A·41 | 12 | appendix-section-properties-sine-cosine |
| A·42 | 13 | appendix-section-addition-theorems-sine-cosine |
| A·5 | 14 | appendix-section-periodicity-exp |
| A·51 | 15 | appendix-section-solution-exp-equation |
| A·52 | 16 | appendix-section-trigonometrical-equations |
| A·521 | 17 | appendix-section-principal-solution |
| A·522 | 18 | appendix-section-continuity-argument |
| A·6 | 19 | appendix-section-logarithms-complex |
| A·7 | 20 | appendix-section-angle |

Other entries that cite "§ A·n" should point to these ids. Inside the entry, these
targets are also cited: `appendix-fn-argument` (the footnote of § A·12, cited in A·7),
`appendix-fn-pi` (the footnote to § A·5), `appendix-fn-newton` (the § A·22 footnote),
`appendix-p-sine-bound` (§ A·51 (IV)), `appendix-example-tan-x` (§ A·51 example 2).

## Conventions to add

- **Low multiplication dot.** The book sets a full-stop dot, on the line, for a product
  (exp a . exp iβ, 7 . 8, |x₀| . |y₁ − y₀|, |z| . (cos θ + i sin θ)). Since the raised
  point is the decimal point (`{\cdot}`), the low dot is written `\,.\,` so that 7 . 8
  cannot be read as a decimal. PDF 544, 548, 550, 551.
- **Bracketed Note.** "[Note. ...]" (PDF 545) is a `note` block. The enclosing brackets
  and the small-capital word "Note" are left out, since the block supplies the heading.
  A comment records this.
- **Unlabelled indented list.** The reading order in § A·12 (PDF 542) is a list of
  indented lines with no marks. It is written as `<ul marker="">`.
- **Chapter numbers in the text** are written in lower case ("Chapter ii"), as the small
  capitals print them, as the `xref` text to the chapter's id.
- **Log** (the principal logarithm of a positive number) is written
  `\operatorname{Log}`. No macro was added.
- **Labelled lines (I)-(III)** set as a block of formulas (PDF 550) are one `md` with
  `\text{(I)}` labels. The labelled paragraphs (I)-(IV) on PDF 548 stay paragraphs, as
  conventions.md asks for paragraph-set items.

## References to other entries (all `<!-- XREF -->` comments)

§ 2·7, 2·36, 2·53, 2·61, 2·31-2·61, 2·7-2·82 (ch2); § 3·2, 3·32, 3·34, 3·341-3·4,
3·5-3·73, 3·63 (ch3); § 4·13, § 4·13 example 3 (ch4); § 5·7 (ch5); § 20·3 (ch20);
§ 22·732 note (ch22); § 1·5 (ch1). Page references: "cf. p. 9" (PDF 550 footnote †,
page 9 = PDF 21, ch1); "cf. p. 61" (PDF 552, PDF 73, ch4); "p. 64" (PDF 552, PDF 76,
ch4). These keep the printed words, followed by an XREF comment. Whole chapters
("Chapter ii", "Chapters i–iv", "Chapter v") are `xref`s to the chapter ids.

## Judgments for the reviewer

- PDF 543: the display "lim exp z = exp ζ" shows a second, fainter dot after the full
  stop (". ."). This is taken as a speck and left out, with a comment.
- PDF 543, footnote ‡: the general term of the product series is a display in the
  original. A footnote can hold no display, so it is an inline `m`, with a comment.
- PDF 545: the footnote mark * is on the heading of § A·3. It hangs on the first words
  of the section, with a comment, as conventions.md asks.
- PDF 549: the italic sentences ("The equation cos x = 0 therefore has one and only one
  root ...", "Consequently the numbers 2nπ ...", "has period 2πi and that ...") are `em`,
  not theorem blocks. The book sets them inside running text with no heading.
- PDF 551: "Corollary." is a `corollary` block (statement printed roman; PreTeXt sets it
  italic and adds a heading and number).
- The examples (545, 546, 547, 549) are `example` blocks. Their bracketed hints
  ("[We have ...]", "[For cos x > 0 ...]") are paragraphs inside the example, brackets
  kept.
- PDF 550 (II): the left bar of |y₀| in "< ½ |y₀|" is faint. It is kept, with a comment,
  since the modulus needs it.
- PDF 552: the two lines f(x) = ... with their ranges in parentheses are aligned in two
  columns, as printed.
- Small type: only the bracketed Note (PDF 545) is clearly set in smaller type, and it is
  a `note` block. The examples look the same size as the text.

## What looks wrong in the original (kept as printed)

Nothing confirmed. OCR errors seen and not taken over: "thé" (541), "und so" for
"and so" (548; the image shows "and so"), "difticulty" (552; the image shows
"difficulty"), "frigonometry" (552).

## Unreadable

None.
