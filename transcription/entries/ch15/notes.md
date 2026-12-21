# Notes: Chapter XV, Legendre functions (ch15)

PDF 308–342, printed pp. 296–330. Transcribed into `source/entries/ch15.ptx`; `./scan validate`
is clean ("validation: clean", every reference has its target). No macros were added to
`source/main.ptx`. One figure cropped (`assets/ch15-figure-1.pdf/.svg`).

## What was done

- Pass 1: manifest (`manifest.md`): 25 sections, references, 50 Miscellaneous Examples, one figure.
- Pass 2: prose from `./scan pagetext`, checked against the close-ups; all mathematics from the
  close-ups, with about 110 zooms (in `zoom/`) for look-alike letters, relation signs, faint
  print, and the page whose close-up was a fragment (PDF 311: its close-up `311-1.png` shows only
  a corner of the page, so the whole page was read from four zooms `p311a`–`p311d`).
- Pass 3: `./scan validate` clean. 271 `md` displays. Display counts were checked page by page
  while writing; every formula set on its own line is an `md`.
- Markup choices follow ch14 (the neighbour already reviewed): sections for every decimal
  article, `example` for the small-type examples inside sections, `exercises`/`exercise` for the
  Miscellaneous Examples, "Small type in the original" comments, footnotes on headings hung on the
  first word of the section with a comment, page comments `<!-- page N (PDF M) -->`.

## a / α, and other look-alikes, page by page (each settled on a 600-dpi zoom, or more)

- PDF 308: "If a, b and δ …", `p308a`: Latin a (closed bowl, stem).
- PDF 312: μ, ν in Example 2 (iii), `p312a`: Greek.
- PDF 316: a_0, a_1 … a_n, `p316a`: Latin a. PDF 317: a_m, `p317d`: Latin a.
- PDF 326: "coth a = z" and the upper limit, `p326a`: Latin a.
- **PDF 327–328 (§ 15·4)**: two different letters are printed. The ellipse through z has a thin
  letter with a stem (Latin a: "cosh a", "cosh(a + iθ)", "exp(2a)"); the ellipse through t has a
  heavier, rounder letter with a tail (α: "cosh α", "exp α", "n(a − α)", "a < α", "α remaining
  constant"). Zooms `p327a`–`p327g`, `p328a`–`p328c`. Transcribed as a and α accordingly. The
  `p328b` zoom ("provided a < α") shows both side by side and is the clearest place.
- PDF 329: a_n, `p329e`: Latin a (the thin letter of PDF 327).
- **PDF 332 (§ 15·61)**: the text says "where α is the value of φ" and "|arg(z²−1)^½ + α| < π",
  both the rounded α (`p332a`, `p332c`), but both limits of the integral ∫_a^{2π+a} print the thin
  letter with a stem, Latin a (`p332b`, and `p332d` at 1200 dpi). **Kept as printed (a in the
  limits, α in the text); a reviewer should decide whether the limits are to be read as α.**
- PDF 334 (§ 15·71): "cosh a, cosh a′", "a + iβ = ξ", "cosh(a ± a′)", `p334a`–`b`: a letter with a
  stem, read as Latin a (it is heavier than the thin a of PDF 327, much like the a of PDF 338).
  Reviewer may wish to compare with the α of PDF 328.
- PDF 338, Example 17 ("r = 1 + a{…}", "where a is small", "a²"), `p338a`–`b`: heavy letter with a
  closed bowl and stem, read as Latin a. Example 18 (r = a{1 + εP_n}), `p338c`: thin Latin a;
  Example 19 a_n, `p338e`–`f`: Latin a.
- PDF 340, Example 31 (exponent a, and B_m), `p340a`–`b`: Latin a. PDF 342, Example 48 F_{a,n},
  `p342d`: Latin a. Examples 25, 26 (PDF 339) and 49 (4) (PDF 342): read as Latin a from the close-up
  (the zoom for Example 26, `p339a`, missed the place; the close-up shows the thin a).
- ν in § 15·8 and Examples 36, 42 (PDF 335–336, 340–341), `p335d`: Greek ν (pointed foot, hooked
  left stroke). λ (Example 42) and σ_n (Example 43) are Greek by shape; ξ (Example 6 of § 15·23 and
  § 15·71) has the stacked curls.

## Relation signs (each zoomed)

All the "less/greater than or equal" signs in this chapter are the **slanted** forms, written
`\leqslant` / `\geqslant`: PDF 308 (`p308a`), 309 (`p309a`), 311 (`p311e`), 315 (`p315a`, `p315b`),
317 (`p317b`, `p317c`), 318 (`p318a`), 322 (`p322a`), 327 (`p327e`, `p327g`, `p327h`), 328 (`p328a`),
329 (`p329b`, `p329c`), 335 (`p335c`), 337 (`p337b`), 341 (`p341a`), 342 (`p342a`; the (n ⩾ 1) of
Example 49 from the close-up, the zoom `p342b` catching only part of it). No upright ≦ seen.
Strict < and > confirmed on PDF 311 (`p311f`), 317 (`p317a`, `p317e`), 319 (`p319a`, `p319b`),
320 (`p320a`), 321 (`p321a`), 329 (`p329d`), 330 (`p330b`).

## Kept as printed (what looks wrong in the original)

- PDF 314 (§ 15·21, "Therefore …"): the numerator of the last fraction is the digit **2**
  (zoom `p314a`: round top, like the 2 of 2^{n+1}), where the argument requires z. Kept, comment.
- PDF 322 (§ 15·3): "let |arg(z − t)| → arg z as t → 0": absolute bars are printed round
  arg(z − t) (zoom `p322b`). Kept.
- PDF 323 (§ 15·31): both exponentials in "e^{nπi}∫_0^{(1−)} … + e^{nπi}∫_0^{(−1+)} …" print +nπi
  (zoom `p323a`). Kept without comment (not certainly wrong).
- PDF 318 (§ 15·23): "radius |z² − 1|^½. so that, on C," — a full stop is printed (zoom `p318b`). Kept.
- PDF 333 (§ 15·7, last line of the A_m display): the inner integral's lower limit is printed π
  with no minus sign (zoom `p333c`, 1200 dpi), where the lines above have −π. Kept as printed,
  comment. **Raise with a reviewer**: the sign may have failed to print.
- **PDF 335 (§ 15·8 (II), "whence")**: the exponent of (z² − 1) is printed "½r" with a blank gap
  before it and no visible minus (zooms `p335a`, `p335g` at 1200 dpi); the relation with P_n^r
  requires −½r. Kept as printed, comment. **Raise with a reviewer** (a minus that did not print?).
- PDF 337, Example 8: P_m‴ (three primes), as printed (`p337a`).
- PDF 338, Example 22: "log((r − z)/(r + z))" as printed.

## Faint or broken marks read at their sensible reading (comments in the file)

- PDF 308: a speck above the P of the general formula for P_n(z): ignored.
- PDF 318: the "a" of "applicable" in "(A) Proof applicable …" is damaged (looks like d).
- PDF 323, Example 1: the variable of integration is faint; read as v, as in the hint (`p323c`).
- PDF 326: a speck after "2 arg{(z+1)^½ + (z−1)^½}" before "has": ignored.
- PDF 333: the exponent n + 1 in the last line of the A_m display is a worn sign with a faint
  upright stroke (`p333b`), read as +.
- PDF 334: a speck between P_n^m and (x) in the Ferrers form of the addition theorem: ignored.
- PDF 335: footnote "cos β′ > 0": the relation sign is faint and broken (`p335f`), read as >.

## Other judgments for the reviewer

- Footnotes on headings (§§ 15·11, 15·12, 15·22, 15·23, 15·231, 15·33, 15·34, 15·4, 15·41, 15·7,
  15·8, and "Miscellaneous Examples†") are hung on the first word of the section (of Example 1 for
  the last), per the conventions, with a comment.
- PDF 315: the footnote mark * is printed twice (after "coefficients" in two paragraphs) for one
  footnote ("The reader is recommended to justify these processes."); the note is attached to the
  first, the second recorded in a comment.
- PDF 325: the footnote to Example 2 of § 15·32 is printed in two paragraphs; it is one here.
- PDF 336: the footnote on "Heine*" in the References cannot be an `fn` (a `biblio` admits none); it
  is a `note` inside that `biblio`, with a comment.
- Page references: "See p. 311, footnote" (PDF 329, § 15·5 footnote) is an xref with the printed
  words to the footnote `ch15-fn-arg-z` (PDF 323); "cf. p. 313, footnote *" (Example 22, PDF 338) is
  an xref to `ch15-fn-q-cut` (PDF 325).
- The run-in sub-heads "(A) Proof applicable only to the Legendre polynomials." and "(B) Proof
  applicable to the Legendre functions, …" (§ 15·23) are paragraphs with the italic words in `em`
  (ids for the later reference "§ 15·23 A").
- The display of § 15·14 with its right-hand brace of two cases is written with `cases`; the
  result of § 15·51 with `aligned` and a right brace; the large brace of Example 2 of § 15·231
  (PDF 322) with an `array`. Leaders (……(I)) are not kept; the labels are `\tag`s.
- The Miscellaneous Examples' "1–30" in the footnote is a range xref.
- Figure (PDF 313): unnumbered and uncaptioned in the original; `caption` left empty. PreTeXt will
  number it.

## Renumbered divisions

Every decimal article is a `section`, numbered by PreTeXt in sequence; every reference in this
entry carries the printed label as `xref` text.

| printed | PreTeXt | xml:id |
|---|---|---|
| § 15·1 | 15.1 | ch15-section-legendre-polynomials |
| § 15·11 | 15.2 | ch15-section-rodrigues-formula |
| § 15·12 | 15.3 | ch15-section-schlafli-integral |
| § 15·13 | 15.4 | ch15-section-differential-equation |
| § 15·14 | 15.5 | ch15-section-integral-properties |
| § 15·2 | 15.6 | ch15-section-legendre-functions |
| § 15·21 | 15.7 | ch15-section-recurrence-formulae |
| § 15·211 | 15.8 | ch15-section-polynomial-expansion |
| § 15·22 | 15.9 | ch15-section-murphy-expression |
| § 15·23 | 15.10 | ch15-section-laplace-integrals |
| § 15·231 | 15.11 | ch15-section-mehler-dirichlet |
| § 15·3 | 15.12 | ch15-section-second-kind |
| § 15·31 | 15.13 | ch15-section-q-power-series |
| § 15·32 | 15.14 | ch15-section-q-recurrence |
| § 15·33 | 15.15 | ch15-section-q-laplacian-integral |
| § 15·34 | 15.16 | ch15-section-neumann-formula |
| § 15·4 | 15.17 | ch15-section-heine-development |
| § 15·41 | 15.18 | ch15-section-neumann-expansion |
| § 15·5 | 15.19 | ch15-section-ferrers-associated |
| § 15·51 | 15.20 | ch15-section-associated-integral-properties |
| § 15·6 | 15.21 | ch15-section-hobson-definition |
| § 15·61 | 15.22 | ch15-section-associated-laplace |
| § 15·7 | 15.23 | ch15-section-addition-theorem |
| § 15·71 | 15.24 | ch15-section-addition-theorem-functions |
| § 15·8 | 15.25 | ch15-section-gegenbauer-function |

(ch14 already points at § 15·21 with an `XREF` comment; it can now be `ch15-section-recurrence-formulae`.)

## References to other entries

Resolved as xrefs: ch11 (Chapter xi), ch12 §§ 12·41, 12·43 (`ch12-section-beta-gamma`,
`ch12-section-pochhammer`), ch14 §§ 14·51, 14·53, 14·6, 14·7. Left as printed with `<!-- XREF -->`
(entries not yet transcribed): §§ 2·52, 4·2, 4·5, 4·7, 5·22, 5·31, 5·5, 6·21 (and its example 1),
6·23, 9·11, 9·12, 18·4.

## Conventions to add

- **ν**: Gegenbauer's C_n^ν (§ 15·8, Examples 36, 42) prints Greek ν; write `\nu`.
- **α beside a**: in § 15·4 (PDF 327–328) a and α are printed side by side as two different
  quantities (thin a with a stem; heavier round α with a tail); `p328b` is a good reference crop.
- Operators: `\operatorname{cosech}`, `\operatorname{arc\,cosh}`, `\operatorname{arc\,sin}`.
- Riemann P-scheme: `P \begin{Bmatrix} … \end{Bmatrix}` with an empty fourth cell above and below
  the variable (as already in ch10 and ch14).
- A footnote printed on a name in a chapter's References: a `note` with a `p` inside the `biblio`.
