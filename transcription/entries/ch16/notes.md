# Notes: ch16, Chapter XVI, The confluent hypergeometric function

PDF pages 343–360 (printed 331–348). File: `source/entries/ch16.ptx`.

## What was done

- Pass 1: read the OCR of all 18 pages and every close-up; wrote `manifest.md`.
- Pass 2: transcribed the entry page by page. Prose comes from the OCR, checked against the
  close-ups; all mathematics comes from the close-ups, with 600–900 dpi zooms (in `zoom/`) for every
  look-alike glyph and relation sign and wherever a formula was doubtful. Page comments
  `<!-- page N (PDF M) -->` are at each page start.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count checked page by page against the scan. Every page agrees: 343: 3, 344: 5,
  345: 7, 346: 6, 347: 6, 348: 7, 349: 7, 350: 5, 351: 7, 352: 9, 353: 8, 354: 7, 355: 8,
  356: 8, 357: 4, 358: 10, 359: 9, 360: 10, for 126 `md` in all. One more display, in a
  footnote on PDF 347, is set inline (see Judgments).
- No macros were added to `main.ptx`. No figures.

## Glyph checks (which line settled each page)

The k / κ question: every k in the chapter has an ascender, so all are written as k. Nothing here
looks like an x-height κ.

- PDF 344: "− ay = 0, of which ₁F₁(a; ρ; z)" (p344b, p344c). Both are Latin a.
- PDF 345: Kummer's relation "F(2a, 2β; a+β+½; x)" at 900 dpi (p345d). These are closed bowls with
  an upright stem, so Latin a, printed beside a Greek β. **Reviewer:** the shape says a, but the
  formula is usually written with α. I kept a. Relation signs: "0 ⩽ x ⩽ ½" and "|arg(−t)| ⩽ π"
  are the slanted ⩽ (p345b, p345c).
- PDF 346: "(a + b/z + c/z²)" and "where a, b, c" (p346d, p346e) are Latin a. "R(k−½−m) ⩽ 0" is the
  slanted ⩽ (p346a).
- PDF 347: the lower limit in "∫_a^b e^{−t²−x²/t²}dt" (p347c) is Latin a. "|arg{−log z}| < π" is a
  plain < (p347b).
- PDF 348: in "|arg z| ⩽ π − α" (p348a), α is the Greek letter. The inequality block (p348b) uses
  slanted ⩽ and ⩾ throughout. "|R_n| ⩽" (p348c) is slanted ⩽. "|arg z| < π" (p348d) is a plain <.
- PDF 349: in the bound for |R_n| (p349a) the sign is a plain <. In "|arg z| ⩽ π − α < π" (p349b)
  the first sign is the slanted ⩽. "|arg z| < 3/2 π" (p349c) is a plain <.
- PDF 350: "|arg z| ⩽ 3/2π − α < 3/2π" (p350a, p350b) has the slanted ⩽. ξ is shown by its three
  stacked curls. α is Greek.
- PDF 351: "π ⩽ |arg z| < 3/2π" (close-up, p351a): slanted ⩽, then a plain <.
- PDF 352: "R(s) ⩾ 0" (p352a) is the slanted ⩾. Examples 1 and 2 (p352b, p352c) use plain <
  throughout.
- PDF 353: "|arg z| < ¾π" (p353b) is a plain <.
- PDF 354: "a D_{−n−1}(iz)" and "a = (2π)^{−½}…" (p354a, p354d) are Latin a. The ranges (p354b,
  p354c) use plain < and >.
- PDF 355: "−π ⩽ arg z ⩽ π" (p355b) has the slanted ⩽. The range "−¼π > arg z > ¾π" (p355a) uses
  plain >. "aD_n(z) + bD_{−n−1}(iz)" (p355c) is Latin a.
- PDF 357: "a₀D₀(z) + a₁D₁(z) + …" (p357b) is Latin a.
- PDF 358: "(a₂ + b₂x)" and "− aη = 0" (p358a, p358b) are Latin a. "|arg z| < ½π" (p358c) is a
  plain <.
- PDF 359: Ex. 11, "|arg z| < ¼π" is a plain < and "|arg(1+t)| ⩽ π" a slanted ⩽ (p359d). Ex. 13,
  "arg a", "(¼ − a)", "a^{½(m+1)}" and "1 − ½a^{−1}" are all Latin a (p359f, p359b, p359e); the first
  two are in a heavier face.
- PDF 360: no a or α. All relation signs are a plain < (close-ups). σ has the level tail, so it is
  the Greek σ.

## Could not settle / UNREADABLE

- PDF 355, § 16·6, the value of a: "Γ(½−½n)/(Γ(½)2^{½n}) 2 ^{½n} i sin(nπ)Γ(−½n)". The page
  shows a blank space where a minus sign should stand before the second ½n (p355h). I supplied the
  minus, because the stated result 2iΓ(−n) sin nπ requires it, and left an `UNREADABLE` comment.

## Looks wrong in the original (kept as printed; each confirmed on a zoom)

- PDF 345: in the coefficient displays the last numerator factor is "(n − m + ½)" (p345e). The
  product (½+m)(3/2+m)… would suggest "n − ½ + m".
- PDF 347: in the first line of W_{−¼,¼}(x²), the bracket (1 + t/x²) has no exponent, and a space
  stands before x^{½} (p347d). The exponent −½ appears to be lost.
- PDF 347, footnote *: "Erf(x) = ∫₀ˣ e^{−t²}dt = π^{½} − Erfc(x)" (p347f). One would expect ½π^{½}.
- PDF 353: "z^{−½}M_{½n+¼,−¼}(½z²) = 2^{−¼}e^{−¼z²}₁F₁{−½n; −½; ½z²}" (p353a). The second argument
  is printed −½. By § 16·1's notation it should be +½.
- PDF 355: "To obtain a formula valid in the range −¼π > arg z > ¾π" (p355a). This is presumably
  −¾π.
- PDF 355: "∫₀^∞ e^{−n} u^{−½n−1} du" (p355g). The exponent of e is printed as an n, unlike the u
  beside it; one would expect e^{−u}.
- PDF 349 and 350: some integrals are printed with an upper limit only: "∫^{±∞} e^{−α|t|}…" (350),
  and "∫^{(0+)}" and "∫^{(z+)}" in § 16·7 (356). Kept as printed.

## Faint marks read at their sensible value (commented in the file)

- PDF 345: the lower limit of the W_{k,m} contour integral is worn and looks like an italic x
  (p345h). I read it as ∞, as in the same integral on PDF 346.
- PDF 348: the modulus bars round (1 + t/z) and in "|arg z|", "|z|" are broken. On the second line
  of the inequality block no bars are visible at all (p348b). I supplied them, as the first line
  requires.
- PDF 355: the lower limit of the final D_n integral is worn (p355f). Read as ∞.
- PDF 359: the limits of the integral defining E_n(x) in Ex. 15 are worn. Read as ±∞.
- PDF 357: the dash in Adamoff's page range "127 143" is faint. Read as a dash.
- PDF 347, footnote ‡: "higher" loses its final r at the edge of the scan. Written in full.

## Judgments for the reviewer

- **Structure.** All printed sections (16·1, 16·11, 16·511, …) are flat PreTeXt sections, as in
  ch15. The chapter References and the Miscellaneous Examples follow ch15's markup.
- **Small type.** It is marked by `<!-- Small type in the original -->` comments. This covers the
  two bracketed Notes (PDF 344, 348), all the examples inside sections, the note at the top of
  PDF 355, and the whole of § 16·6, heading included.
- **"Note."** It is printed in small capitals. It is written as plain "Note.", because `sc` is not
  allowed in a `p`.
- **Footnote with a display (PDF 347, Erf).** PreTeXt allows no `md` in a `fn`, so the formula is set
  inline with `\displaystyle`. A comment records this.
- **Footnote marks on a heading or example number.** "Definition†" in the heading of § 16·12 and
  "8*" in the Miscellaneous Examples. In both cases the note is hung on the first word of the text,
  per the conventions.
- **Italic conclusions.** The italic conclusions in § 16·3 ("That is to say, the asymptotic
  expansion … for large values of |z|, when …") and in § 16·4 ("I has the same asymptotic
  expansion as W_{k,m}(z)") are `em` inside the argument. I did not make them `theorem` blocks,
  since they are the closing words of a running argument rather than set-off statements. A reviewer
  may prefer a theorem block for the first.
- **"Therefore" (end of § 16·6, PDF 355).** It is italic in print, so it is `<em>`.
- **Attributions.** "(Barnes.)", "(Whittaker.)", "(Watson.)", "(Adamoff.)" and "(Milne.)" are kept
  as text at the end of the example, as ch15 does with "(Math. Trip.)".
- **Dotted leaders.** The leaders before the labels (A), (B), (C) are not kept, as in ch15.
- **Roman numerals.** Volume numerals printed in small capitals (lvi., xxxv., lxxxi.) are written in
  lower case, as ch15 does.

## Renumbered divisions

PreTeXt cannot keep the printed decimal labels, so the sections are numbered in sequence. Every
reference inside this entry is an `xref` with the printed label as custom text. A reference to
one of these from another entry should point to the `xml:id`.

| printed | PreTeXt | xml:id |
|---|---|---|
| § 16·1 | 16.1 | ch16-section-confluence |
| § 16·11 | 16.2 | ch16-section-kummer-formulae |
| § 16·12 | 16.3 | ch16-section-definition-w |
| § 16·2 | 16.4 | ch16-section-various-functions |
| § 16·3 | 16.5 | ch16-section-asymptotic-expansion |
| § 16·31 | 16.6 | ch16-section-second-solution-w |
| § 16·4 | 16.7 | ch16-section-barnes-integrals |
| § 16·41 | 16.8 | ch16-section-relations-w-m |
| § 16·5 | 16.9 | ch16-section-parabolic-cylinder |
| § 16·51 | 16.10 | ch16-section-weber-second-solution |
| § 16·511 | 16.11 | ch16-section-weber-relation |
| § 16·52 | 16.12 | ch16-section-weber-general-asymptotic |
| § 16·6 | 16.13 | ch16-section-weber-contour-integral |
| § 16·61 | 16.14 | ch16-section-weber-recurrence |
| § 16·7 | 16.15 | ch16-section-weber-integer |

References to other entries are written as printed, each followed by an `<!-- XREF: … -->`
comment:

- ch3: § 3·73
- ch4: § 4·44
- ch5: § 5·32; Chap. v, example 6
- ch10: § 10·8
- ch12: §§ 12·14, 12·2, 12·22
- ch13: § 13·6
- ch14: §§ 14·11, 14·5, 14·6; examples 12 and 13 on p. 292

Whole-chapter references (Chapter xiv, Chapter xvii) are `xref`s to ch14 and ch17.

## Conventions to add

- **Surds with brackets.** √(2π) and √(3/2n) are printed with the radical over a bracketed group.
  They are written `\sqrt{(2\pi)}` and `\sqrt{\left(\frac{3}{2n}\right)}`, keeping the brackets.
  A short radical over a single symbol (√n, √2, √π) is written `\sqrt{n}` and so on.
- **Stacked cos/sin** (one of two functions, chosen by parity): `\genfrac{}{}{0pt}{}{\cos}{\sin}`.
- **Raised decimal point inside mathematics** (A = ·0742…, 3·35…): written `{\cdot}0742\ldots`.
- **Product dot between factors** ("2^{4p} . p!", "1 . 3 … (2p−1)", "2 . 4z⁴"): written `\,.\,`, as
  ch15 does.
- **Small-capital "Note."** at the head of a bracketed note: written as plain "Note.".
- **A displayed formula in a footnote** is set inline with `\displaystyle`, with a comment.
