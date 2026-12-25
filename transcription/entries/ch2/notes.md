# Notes: Chapter II, The Theory of Convergence (ch2)

Printed pages 11-40, PDF 23-52. Entry file `source/entries/ch2.ptx`; manifest in
`transcription/entries/ch2/manifest.md`. `./scan validate`: clean, every reference has its target.

## What was done

- Pass 1: OCR of PDF 23-52 read in full; manifest written (divisions, items, ids).
- Pass 2: every page image viewed once, and every display, relation sign, modulus bar and
  doubtful letter read from zooms (300-600 dpi), saved in `transcription/entries/ch2/zoom/`.
  Prose from the OCR checked against the images. A page comment `<!-- page N (PDF M) -->` at
  each page start.
- Pass 3: `./scan validate` clean. No HTML/PDF build (left to worker and reviewer).
- No macros added to `main.ptx`. No figures (the chapter has none).

## Structure

- Chapter title written "The theory of convergence" (sentence case, as ch1 and the survey; the
  scan prints it in capitals, "THE THEORY OF CONVERGENCE", PDF 23). The placeholder had title
  case. Reviewer may prefer otherwise.
- Every decimal article is a flat `section` (book practice: ch10, ch12, ch13 ...), `xml:id`
  `ch2-section-…`; every internal reference is an `xref` with the printed label as custom text.
- Examples inside sections are `example`; "Corollary." blocks are `corollary` (their run-on
  "For, ..." arguments are plain paragraphs after the block, since no "Proof" is printed);
  Pringsheim's Theorem (small-capitals run-in head, PDF 40) is a titled `theorem`.
  Corollary (i) of § 2·31 has the title "Abel's test for convergence".
- Theorems the book states as italic sentences inside running prose (§§ 2·1, 2·2, 2·22, 2·301,
  2·31, 2·34, 2·35, 2·36, 2·37, 2·52, 2·53, 2·6, 2·61, 2·7, 2·81, 2·82) are kept as `em`, as
  the book's other entries do (ch10, ch12). **Judgment for review**: the standing rule says a
  heading-less theorem is still a `theorem`; I followed the book's existing practice because
  these statements are fragments of running sentences ("We shall now shew that *a series ...*").
  Words printed roman inside an italic statement (emphasis by contrast: "independent" PDF 29
  and 34, "positive" PDF 35, "any" PDF 40) are left outside the `em`.
- "[Note. ...]" (small capitals "Note", PDF 33, 34) kept as bracketed paragraphs, "Note." plain.
- Small type marked by comments `<!-- Small type in the original ... -->`.
- Footnote marks on headings (§§ 2·1, 2·21, 2·22, 2·301, 2·31, 2·35, 2·36, 2·5, 2·51, 2·53,
  2·6; Pringsheim's Theorem) hung on the first words with a comment (conventions.md). Where the
  first words are inside an italic statement, the `fn` follows a closed `em` (PreTeXt allows no
  `fn` in `em`).
- Euler's three series (PDF 28) carry hand tags `\tag{a}`, `\tag{b}`, `\tag{c}`, ids
  `ch2-eq-euler-a/b/c`, referred to by `xref text="custom"`.

## Renumbered divisions

All printed articles become PreTeXt sections numbered in sequence (§ 2·1 → 2.1, § 2·11 → 2.2,
§ 2·2 → 2.3, … ; in a book with parts the displayed number may carry the part level).

| printed | xml:id |
|---|---|
| 2·1 | ch2-section-limit-of-sequence |
| 2·11 | ch2-section-order-of |
| 2·2 | ch2-section-increasing-sequence |
| 2·21 | ch2-section-bolzano-weierstrass |
| 2·211 | ch2-section-greatest-of-limits |
| 2·22 | ch2-section-cauchy-condition |
| 2·3 | ch2-section-infinite-series |
| 2·301 | ch2-section-abel-inequality |
| 2·31 | ch2-section-dirichlet-test |
| 2·32 | ch2-section-absolute-conditional |
| 2·33 | ch2-section-geometric-series |
| 2·34 | ch2-section-comparison-theorem |
| 2·35 | ch2-section-cauchy-test |
| 2·36 | ch2-section-dalembert-test |
| 2·37 | ch2-section-general-theorem |
| 2·38 | ch2-section-hypergeometric |
| 2·4 | ch2-section-changing-order |
| 2·41 | ch2-section-fundamental-property |
| 2·5 | ch2-section-double-series |
| 2·51 | ch2-section-summing-double |
| 2·52 | ch2-section-absolute-double |
| 2·53 | ch2-section-multiplication |
| 2·6 | ch2-section-power-series |
| 2·61 | ch2-section-derived-series |
| 2·7 | ch2-section-infinite-products |
| 2·71 | ch2-section-product-examples |
| 2·8 | ch2-section-infinite-determinants |
| 2·81 | ch2-section-determinant-convergence |
| 2·82 | ch2-section-rearrangement |

Examples: `ch2-example-<section-slug>-<n>` (e.g. § 2·2 example 1 = `ch2-example-increasing-1`);
Miscellaneous Examples `ch2-example-1` … `ch2-example-21`. Other entries citing "§ 2·2
example 1" etc. can point at these.

## References to other entries (XREF comments)

§ 1·4 (PDF 26, 29) → ch1; § 5·4 (PDF 28) → ch5; § 7·5, § 7·6 (PDF 45, 46) → ch7. The
*Appendix* (PDF 33, 42, 44) is an `xref` to `appendix`.

## Conventions to add

- Upper and lower limits ("lim" with a bar over or under it): `\overline{\lim_{n \to \infty}}`
  in displays, `\overline{\lim}` / `\underline{\lim}_{n\to\infty}` inline (PDF 25, 33, 35, 42, 43, 51).
- ≶ in "i ≶ k" (PDF 48) written `\lessgtr` (as conventions.md lists).
- Rows of dots in determinants and arrays: a row of `\cdots` cells (MathJax has no `\multicolumn`).
  A determinant printed with a rule on one side only (PDF 48) is `\left| … \right.`.
- A reader's ink marks in this copy are not transcribed (PDF 39, PDF 52), with a comment.
- "Note." in small capitals written plain.
- Ditto marks in the References (PDF 50) written as the name they repeat, with a comment.

## Supplied marks (broken or missing in the print, meaning unchanged)

Each has a comment in the source.
- PDF 26: opening modulus bar of | G − x_{n+q} | (nothing shows at 600 dpi).
- PDF 28: closing bar of | a₁ + a₂ + a₃ | and opening bar of | a₁ + … + a_m |.
- PDF 34: faint bars round u_{n+1}/u_n in the two displays of § 2·36; closing bar of the Note's
  | u_{n+1} ÷ u_n |.
- PDF 35: closing bar of | z | in Example 3.
- PDF 36: some bars of the first |z| = 1 display broken; second line printed without bars, kept so.
- PDF 38: closing bar of | S_n − S |.
- PDF 40: closing bar of | u_{μ,ν} | and bars of | b₁ | + | b₂ | ….
- PDF 42: bars of | u_{n+1}/u_n | = n | z |.
- PDF 43: fraction bar of M/r₁ and closing bar of | z |.
- PDF 45: fraction bar of sin z / z (first factor, Example 2).
- PDF 47: sign before 1/(2k) in the exponent (two faint specks), read as minus.
- PDF 49: left rule of von Koch's determinant (faint traces).
- PDF 33: the bar over "lim" in the Note is printed short (over "m" only); read as upper limit.
- PDF 38: "Bromwich" in the footnote † has a broken h that looks like b.
- PDF 39: "c.ndition" has a broken o; written "condition".

## Kept as printed (look wrong; zoomed to confirm the page prints them so)

- PDF 31: 1/2^s + 1/3^s < 2/2^s **<** 1/2^{s−1} (and likewise 4/4^s < 1/4^{s−1}), though the
  middle and right sides are equal.
- PDF 33: "n ⩾ m, |u_n|^{1/n} ⩽ ρ" then "when n > m, |u_n| < ρ^n".
- PDF 37: "so that S_n = σ_{2n} − σ_n" (the computation uses S_{2n}).
- PDF 38: "therefore S_m′ → S" (the argument is about S_k′).
- PDF 39: u_{μ,ν} = (S_{μ,ν} − S_{μ,ν−1}) − (S_{**μ,ν−1**} − S_{μ−1,ν−1}); a reader has struck out
  the third suffix in ink and written "μ−1, ν". **Question for reviewer** only in that the
  printed form is kept.
- PDF 48: the factor (1 − z/(rπ)) e^{**rπ**}: the exponent is printed "rπ" with nothing above it
  (600 dpi); the argument needs e^{z/(rπ)}. **Raise for reviewer**: kept as printed, since the
  page shows no z or fraction bar; possibly a dropped piece of type.
- PDF 51: Misc. Example 15, a_{0,n} = 2^{−n} (no minus sign; the stated sums suggest −2^{−n}).
- PDF 25, 28, 39, 41: "Analyse Algébraique" kept; the book's Additions and Corrections (PDF 12)
  says read "Algébrique". Its additions for p. 15 and p. 36 are not inserted.

## Letter judgments

- PDF 28 (small type): Gauss' series 1 + (α . β)/(1 . γ) x: the squat heavy letter beside β, γ
  read as **α** (conventions.md).
- PDF 49 (von Koch's determinant) and PDF 50 (Misc. Examples 7, 8): letters beside β read as
  **α** by the same rule. The shape alone is not decisive; reviewer may check against PDF 303.
- PDF 50 Ex. 1, PDF 51 Ex. 9 and 15, PDF 52 Ex. 20: Latin **a** (thin, wider, beside b, k, m).
- PDF 29: Corollary (i) of § 2·31, "| u_n | < κ, where κ is independent of n": an x-height letter
  with no ascender, read as **κ** (conventions.md says flag it: flagged here).
- PDF 51 Ex. 11: ν (number of digits), Greek by shape, as the suffixes μ, ν of § 2·5; the OCR
  reads "v".
- PDF 33: "a number k, independent of n" has an ascender: Latin k.

## Other

- The `xi:include` comment in `source/main.ptx` still says "printed pages 11-12"; the chapter
  runs to p. 40 (survey). Not changed: the job allows only macro edits to main.ptx.
- Display count was checked page by page against the images.
