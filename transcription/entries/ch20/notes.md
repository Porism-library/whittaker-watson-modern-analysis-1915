# Notes: ch20, Elliptic functions. General theorems and the Weierstrassian functions

Printed pages 422-454, PDF 434-466. Written to `source/entries/ch20.ptx`.

## What was done

- Pass 1: OCR text of PDF 434-466 read; every page image looked at; manifest in
  `manifest.md` (divisions, numbered items, ids).
- Pass 2: prose taken from the OCR and checked against the page images; all mathematics
  read from the page images, dense displays zoomed (zooms in `zoom/`, names cited in the
  comments of the source).
- Structure follows ch17: each printed section (20·1 ... 20·7) is a flat `section` with an
  `<!-- Original: § ... -->` comment; references to them are `xref text="custom"` with the
  printed label. Section examples (small type) are `example`; the Miscellaneous Examples
  1-37 are `exercise`s in an `exercises` division; the References are a `references` list of
  raw `biblio`s (small capitals dropped), as in ch17.
- Italic statements without a heading are `theorem`s: § 20·12 (I), (II), (III), (IV)
  (titled "(I)" ... "(IV) Liouville's theorem"), and the restatement in § 20·7 (no title).
  The non-italic (I), (II) of § 20·42 stay as paragraphs.
- No figures, no labelled (numbered) displays, no macros added.
- Pass 3: `./scan validate` clean, every reference has its target.

## Footnotes moved or merged

- PDF 436: footnote * on the heading "(IV) Liouville's theorem*" hung on the first words of
  the statement.
- PDF 447: footnote * on "Abel's*" in the heading of § 20·312 hung on "method" in the first
  sentence.
- PDF 450: footnote * on "The function* ζ(z)" in the heading of § 20·4 hung on "function" in
  the first sentence.
- PDF 459: footnote * on "uniformisation*" in the heading of § 20·7 hung on "theorem" in the
  first sentence.
- PDF 454: the mark † is printed twice ("zeros†", "poles†") with one footnote; the note is
  attached to the first mark, the second is recorded in a comment.

## What looks wrong in the original (kept as printed)

- PDF 436, § 20·12 (III): "write z + 2ω1, z + 2ω2 respectively for f(z)"; the sense asks for
  "for z". Zooms p436for, p436for3.
- PDF 440, § 20·21: the display "℘′(−z) = −℘(z)." has no prime on the right (zoom p440odd).
- PDF 452, § 20·411: the integrals of the second line are in dt with limits t, t + 2ω
  (the variable of the line above is z). Printed so.
- PDF 459, § 20·6 Example 3: the second brace of ℘′(z) has f′(a)/(x − a)², with no 4,
  where the first brace has f′(x)/4(x − a)² (zoom p459ex3b).
- PDF 462, Misc. Ex. 14: the left-hand side is 2φ′(a)/{φ(x + y) − φ(a)}, with x, where every
  other fraction has a (zoom p462c2).
- PDF 465, Misc. Ex. 33: the determinant is in z, the right-hand side in u. Printed so.
- PDF 465, Misc. Ex. 32: "the determinant whose nth row is", the row being in z_i (zoom
  p465e shows n).

## Faint or broken marks (sensible reading kept, with a comment)

- PDF 434: a speck over the e of "be" (OCR "bé").
- PDF 436: a speck at the end of the line after "respectively for".
- PDF 449, 453, 455, 459: dots or specks in the margin before some Examples (OCR read them
  as "*" or "'"); they are not asterisks and are not transcribed (zooms p449star3, p453ex,
  p455ex).
- PDF 457, § 20·54 Example: the v of "B′vw" in the second relation has a faint left stroke
  and looks like c (zoom p457bv2); read as v.
- PDF 460, References: the dash in Weierstrass "pp. 245 255" did not print; supplied.

## For the reviewer (marks that change the mathematics)

- PDF 463, Misc. Ex. 18: the first numerator reads "℘ (u) + ℘′(w)"; the prime on the first
  ℘ is not clearly printed, but the space for it is there and there is a trace at the top
  right of the ℘ (zooms p463c, p463d at 600 and 1000 dpi). Transcribed ℘′(u), with a comment.
  A person with a cleaner copy should confirm.
- a / α in the small type: in Misc. Ex. 22 (PDF 464, "α = ℘(x), β = ℘(y), γ = ℘(z),
  δ = ℘(u)") and Misc. Ex. 31 (PDF 465, poles "z = α, z = β", zoom p465c) the letter beside
  β is squat and of β's weight, so by the conventions' rule it is written α. Elsewhere
  (§ 20·51, § 20·53 Ex. 5, Misc. Ex. 10, 17, 25) the letter is Latin a. Please confirm.
- PDF 442: the constant of integration in y = ℘(±z + α) and ζ = ℘(z + α) is α (round,
  open bowl in the main type).

## Conventions used / to add

- Σ′ with limits under it: `\sum_{m,n}{}^{\prime}` (displays) and `\sum\limits_{m,n}{}^{\prime}`
  (inline), extending the conventions' `\sum{}^{\prime}`; Π′ likewise `\prod_{m,n}{}^{\prime}`.
- "cosec": `\operatorname{cosec}`.
- Congruence "(mod. 2ω1, 2ω2)": `\ (\text{mod. } 2\omega_1, 2\omega_2)`, keeping the printed
  full stop.
- The product dot between factors (2² . 5): `\,.\,`, as in ch17.
- The period-dependent notation ℘(z | ω1, ω2) (§ 20·222 Ex. 2): `\left(z \;\middle|\;
  \begin{matrix} ... \end{matrix}\right)`.
- The omitted factor "∗" in § 20·53 Ex. 3: `\ast`.
- A Roman "(I)" etc. on an italic statement: theorem titled "(I)".

## Renumbered divisions

All printed sections 20·1 ... 20·7 are PreTeXt sections numbered in sequence (as in ch17);
the printed label is kept in each `Original` comment and every reference in the entry
is an `xref` with the printed label.

| printed | xml:id |
|---|---|
| 20·1 | ch20-section-doubly-periodic |
| 20·11 | ch20-section-period-parallelograms |
| 20·12 | ch20-section-simple-properties |
| 20·13 | ch20-section-order |
| 20·14 | ch20-section-zeros-poles |
| 20·2 | ch20-section-construction |
| 20·21 | ch20-section-periodicity |
| 20·22 | ch20-section-differential-equation |
| 20·221 | ch20-section-integral-formula |
| 20·222 | ch20-section-circular-illustration |
| 20·3 | ch20-section-addition-theorem |
| 20·31 | ch20-section-addition-theorem-another |
| 20·311 | ch20-section-duplication |
| 20·312 | ch20-section-abel-method |
| 20·32 | ch20-section-constants-e |
| 20·33 | ch20-section-half-period |
| 20·4 | ch20-section-zeta |
| 20·41 | ch20-section-zeta-quasi-periodicity |
| 20·411 | ch20-section-eta-relation |
| 20·42 | ch20-section-sigma |
| 20·421 | ch20-section-sigma-quasi-periodicity |
| 20·5 | ch20-section-formulae |
| 20·51 | ch20-section-wp-expression |
| 20·52 | ch20-section-zeta-combination |
| 20·53 | ch20-section-sigma-quotient |
| 20·54 | ch20-section-algebraic-relation |
| 20·6 | ch20-section-integration-quartic |
| 20·7 | ch20-section-uniformisation |

## References to other entries (XREF comments)

§ 2·21, § 2·52 (ch2); § 3·4, § 3·61 (ch3); § 4·7 (ch4); § 5·3, § 5·61, § 5·63 (ch5);
§ 6·31 (ch6); § 21·7, § 21·73, § 21·9 (ch21); §§ 22·1, 22·7, 22·741, 22·82 (ch22).
Whole entries are `xref`s: Chapters iii, xiii, xxi, xxii and the Appendix.

## Judgments

- Lines of a display joined by a left-margin word ("Thus", "Hence", "and so", "where",
  "i.e.") are set as the word in the paragraph followed by its own `md`.
- Long two-line displays keep the original's line break (`mrow`s, with `\left. \right.`
  where a brace spans the break).
- § 20·222 and § 20·312 are wholly in small type; this is recorded in their Original comments.
- Dotted rows of the determinants in Misc. Ex. 21 and 33 are rows of `\cdots`.
