# Notes: ch5, Chapter V (PDF 94–122, printed pp. 82–110)

## What was done

- Pass 1: read the OCR text of PDF 94–122 and laid out the manifest (`manifest.md`): 22 sections
  (5·1 … 5·7), References, Miscellaneous Examples 1–15. No figures.
- Pass 2: the whole chapter written into `source/entries/ch5.ptx`, page by page. The prose comes from the
  OCR checked against zooms of every page (two or three zooms at about 256 dpi per page). Every formula
  comes from the zooms, with 350–600 dpi zooms where a glyph was in doubt. Zooms are in
  `transcription/entries/ch5/zoom/` (named pNNNx after the PDF page). Page comments
  `<!-- page N (PDF M) -->` mark every printed page from 82 to 110.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- House style follows ch4: flat `section`s, examples as `example`, small type marked by comments,
  References as raw `biblio`, Miscellaneous Examples as `exercises`/`exercise`.

## Renumbered divisions

The decimal sections are all PreTeXt `section`s, numbered in order. Every reference to one in this entry is
an `xref` with `text="custom"` and the printed label.

| printed | PreTeXt | xml:id |
|---|---|---|
| § 5·1 | 5.1 | ch5-section-elementary |
| § 5·11 | 5.2 | ch5-section-failure |
| § 5·12 | 5.3 | ch5-section-cauchy-definition |
| § 5·13 | 5.4 | ch5-section-heine-borel |
| § 5·2 | 5.5 | ch5-section-cauchy-theorem |
| § 5·21 | 5.6 | ch5-section-integral-formula |
| § 5·22 | 5.7 | ch5-section-derivates |
| § 5·23 | 5.8 | ch5-section-cauchy-inequality |
| § 5·3 | 5.9 | ch5-section-uniform-series |
| § 5·31 | 5.10 | ch5-section-integrals |
| § 5·32 | 5.11 | ch5-section-infinite-integrals |
| § 5·4 | 5.12 | ch5-section-taylor |
| § 5·41 | 5.13 | ch5-section-remainder |
| § 5·5 | 5.14 | ch5-section-continuation |
| § 5·501 | 5.15 | ch5-section-lacunary |
| § 5·51 | 5.16 | ch5-section-identity |
| § 5·6 | 5.17 | ch5-section-laurent |
| § 5·61 | 5.18 | ch5-section-singularities |
| § 5·62 | 5.19 | ch5-section-infinity |
| § 5·63 | 5.20 | ch5-section-liouville |
| § 5·64 | 5.21 | ch5-section-no-essential |
| § 5·7 | 5.22 | ch5-section-many-valued |

Also: "§ 5·2 cor. 2" / "corollary 2" links to `ch5-corollary-cauchy-ring`, and display (A) is
`ch5-eq-A`.

## References to other entries (XREF comments)

ch3: § 3·1 (twice, PDF 94), § 3·7 (PDF 94, 104), § 3·6 (PDF 96), § 3·34 (PDF 104), § 3·61 cor. (ii)
(PDF 105, 118), § 3·73 (PDF 109). ch4: § 4·6 example(s) (PDF 97, 98), § 4·62 (PDF 98, 100, 103, 105, 117),
§ 4·7 (PDF 103), § 4·2 (PDF 104), § 4·44 (II) corollary (PDF 104), § 4·431 (I) (PDF 105), § 4·14 (PDF 108).
ch6: § 6·24 (PDF 119).

## Looks wrong in the original (kept as printed)

- PDF 94: in the series for e^z the numerators are printed z − z′ and (z − z′)², with the prime on the second z
  (zoom p94c). The argument needs z′ − z.
- PDF 98: "With the notation of § 5·12" (the notation is that of § 5·13). Kept, linked to 5·12.
- PDF 101: |∫_γ ε dz| in the middle member, where the argument has v dz (zoom p101a).
- PDF 101: "less than the upper bound of ½|z − a|" ("lower" would be expected). Kept.
- PDF 108: ∫₀¹ (1 − t)^{r−1} f⁽ⁿ⁾(a + th) dt; the argument needs n − 1. At 590 dpi (zoom p108d) the
  letter is an r. It may be an n with a broken left stem. **For the reviewer:** this changes the
  mathematics; I transcribed r.
- PDF 106: in the footnote on Maclaurin's theorem the third term is (z²/2) f″(0), with 2, not 2!.
- PDF 114: "in ascending and descending powers of a" (z − a is meant).
- PDF 121, Misc. Ex. 8: the constant term is a, not a₀ (zoom p121c), unlike Ex. 9 which has a₀.
- PDF 117: the modulus display has 1/(2π) where the previous line had 1/(2πi). The modulus makes it
  harmless; kept.

## Faint or damaged print (sensible reading, with a comment)

- PDF 108: "neighbourhood". The second o of -hood is broken and looks like c.
- PDF 112: Example 1 of § 5·6 (the expansion of e^{x/2 (z − 1/z)} in Bessel coefficients, and the formula
  for J_n(x)) is printed very faint (zoom p112d). The exponent, the (x) arguments of the second line,
  the (−)ⁿ of the general term and part of "J_n(x) =" are only partly visible. They are read from the
  same expressions, printed in full in the solution on PDF 113. This is a supplied reading:
  **the reviewer may wish to confirm it on the scan.** The footnotes on the same page are faint but legible.
- PDF 116 (lower half) and PDF 121 (Ex. 12) are faint but legible at 500–600 dpi. In Ex. 12, z^{m−1}
  stands on the line as a factor, not in the exponent.

## Judgments for the reviewer

- **Theorem blocks.** Statements set in italics without a heading are `theorem`s: Cauchy's theorem
  (PDF 97), Laurent's theorem restated (PDF 112), Liouville's theorem (PDF 117) and the § 5·64 result
  (PDF 117). The words that introduce them ("which may be stated as follows.", "We shall now shew that")
  stay in a paragraph before the block. Statements printed in **roman** (§ 5·3, § 5·31, § 5·32: "Let … Then …")
  are left as plain paragraphs, since the book does not set them as theorems.
- **Corollaries** (italic "Corollary 1." etc., small type) are `corollary` blocks. In Corollaries 2 and 3 of
  § 5·2, the conclusion is in italics inside a roman statement. It is kept as `em`, which the theorem-style
  italics of a corollary will show upright: a typographic inversion only. Corollary 1's proof ("This follows
  from …") is a plain paragraph after the block, because no "Proof" is printed.
- **Greek ν:** § 5·4 Example 2 (a_ν z^ν, the index ν; zoom p106c at 390 dpi) and Misc. Ex. 13 (ν, ν′; zoom p122d
  at 464 dpi) print Greek nu: the curved left stroke, unlike the pointed italic v. Written `\nu`.
- **Inequality signs:** ⩽/⩾ are slanted single-bar throughout this chapter (e.g. PDF 98, 100, 103, 107,
  108, 117). Written `\leqslant`/`\geqslant`. No upright ≦ was seen.
- **"≠"** (PDF 114) written `\neq`.
- **Display (A)** (PDF 107) is hand-labelled `\tag{A}` and referred to by `xref text="custom"`.
- **§ 5·12 Example 1** prints its five items (i)–(v) on two text lines, not as centred displays. They are kept
  inline in one paragraph.
- **The footnote mark § on "aggregate"** (PDF 109) is printed after a space. The fn is attached directly.
- The **dot of multiplication** printed in formulas ("ε l_n √2 . ∫", "M . n!", "1 . 3 … (2l − 1)") is written `\cdot`.
- **§ 5·501** is wholly in small type, noted by a comment on the section.

## Conventions to add

- Greek ν occurs in Chapter V (PDF 106, 122), in addition to the places that conventions.md names.
- Raised multiplication dots in formulas written `\cdot` (as ch4 seems to do).

## Counts

22 sections; 4 theorems, 6 corollaries, 18 examples, 15 exercises, 6 biblio, 1 tagged display, 0 figures.
