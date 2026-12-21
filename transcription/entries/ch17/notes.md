# Notes: Chapter XVII, Bessel functions (ch17)

Entry: `source/entries/ch17.ptx`, printed pages 349–378, PDF 361–390. Validation of the whole
book (`./scan validate`): clean, every reference has its target.

## What was done

- I read the job, the skill (SKILL.md, scans.md, pitfalls.md, identifiers.md), the book's
  conventions and the finished ch16 for house style (sections for numbered articles, `example`
  for examples within sections, `exercises` for Miscellaneous Examples, raw `biblio`).
- Pass 1: manifest in `manifest.md`.
- Pass 2: every page was read from its close-ups beside the OCR text. Mathematics was taken
  from the images, and every relation sign and every a/α was zoomed (zooms are in `zoom/`). The
  pages were written in five chunks, with validation along the way.
- Pass 3: `./scan validate` is clean. I did not build HTML or PDF, as the job says.
- The figure (PDF 369) is cropped to `assets/ch17-figure-1.pdf/.svg`. It has no caption in
  the original, so it has an empty `caption` and a `description`.

## Glyph checks, page by page (a / α, relation signs)

- PDF 362: a, from `1 − 2aθ`, `e^{az}` and `½(u − u⁻¹) − a = t` at 1000 dpi (p362g, h, i).
- PDF 364: `|arg t| ⩽ π` is the slanted `\leqslant` (p364a).
- PDF 365: α, β from `αJ_n(z) + βJ_{−n}(z)` (p365a).
- PDF 368: `|J_n(z)| ⩽ 1` is slanted ⩽ (p368a); `<` in `|arg z| < ½π` (p368b).
- PDF 369: plain < and > (p369a, b).
- PDF 370: a, from `a_0, a_1, … a_{2m}` and `a^{2m+1} = i` (p370d, e); `cos θ > 0` (p370a).
- PDF 372: `{Γ(½ − n)}^{−1} ≠ 0` (p372c); plain < and > in Example 3 (p372a, b).
- PDF 373: plain < (p373a); PDF 374: plain < (p374a, c).
- PDF 375: α, β from `αJ_n(z) + βJ_{−n}(z)` (p375d); plain < and > (p375a–c).
- PDF 376: plain < (p376a). PDF 378: plain < and > (p378a–d). PDF 379: α_0, α_1, α_2 are
  Greek (p379a); plain < (p379b, c).
- PDF 380: a_0, a_1, a_n are Latin (p380a); `n ⩾ N` and `|J_n(z)| ⩽ …` are slanted (p380b);
  plain < (p380c).
- PDF 381: slanted ⩽ in `|t| ⩽ 1` (p381b); plain < (p381c).
- PDF 382: a_0, a_1, … are Latin (p382a); slanted ⩽ (p382b, c); plain > (p382d).
- PDF 384: slanted ⩽ (p384a).
- PDF 385: plain > and ≠ (p385a, d, e, f); a in `a ≠ β`, `J_n(ax)` is Latin (p385a–d).
- PDF 386: slanted ⩽ and ⩾ (p386a–c); a is Latin (p386b, c).
- PDF 387: plain < and > (p387a–e).
- PDF 388: plain > (p388a, c–e); a is Latin, with b and c (p388a, c, f, h).
- PDF 389: plain < and > (p389c–e); a_n is Latin, beside β_n (p389a, b).
- PDF 390: a_{p,q} is Latin (p390a); plain > (p390b); for Example 50 see below.

## For the reviewer: glyphs the conventions do not settle

1. **ν (Greek nu), PDF 384, Miscellaneous Examples 7 and 9.** The conventions say no ν was seen
   and ask for a reviewer if one is met. In Example 9 the letter stands beside μ
   ("for all values of μ and ν", `J_μ(z) J_ν(z)`, `Γ(μ + ν + 2n + 1)`). In Example 7
   (`4ν² − 1`, `J_ν(ψ)`, `J_{−ν}(ψ)`) it has the same shape: a hooked left stroke
   (zooms p384c, d, e). Both are written `\nu`. The `v` of Example 5 ("If v and M") is a Latin
   italic v, rounded at the foot (p384b), and is written `v`.
2. **Latin a beside Greek β.** In Misc. Examples 18–19 (PDF 385), 42 (PDF 389) and 50
   (PDF 390), a letter that pairs with β (and γ) is printed with a closed bowl and an upright
   stem, which is the Latin a. It is transcribed as `a`. Example 50 is the least certain:
   `Γ(a)` is clearly Latin (p390f), and the `a` in the subscript `J_{a−β}`, in `t^{a+β−γ}` and
   in `F(a, β; γ; z)` is taken to be the same letter (p390c, g).
3. **α in § 17·8 (PDF 379) but a in its small type (PDF 380).** The coefficients are printed
   α_0, α_1, α_2 in the text and a_0, a_1, a_n in the small-type paragraph that follows. Each
   is kept as printed.

## Reader's pencil marks (PDF 362)

This copy has a reader's pencil corrections on PDF 362. They are not transcribed:

- **First sum for J_n(z), n ≥ 0.** The print shows `(½z)^n`, and a reader has written "+2r"
  after it (zooms p362a, p362e). The printed exponent `n` is kept, with a comment. (The sum
  three lines above and the series that follows require `n + 2r`, so the print looks wrong.)
  **Please check this one:** if the reviewer reads "+2r" as faint print rather than pencil,
  the exponent should be `n+2r`.
- **Sum for n = −m.** The last character of the exponent `2r − ?` is struck through in pencil,
  with an "m" written above it (p362b, e, f at 1200 dpi). The printed glyph cannot be read.
  `2r − m` is supplied, because n = −m forces it, and an `UNREADABLE` comment is kept.

## Looks wrong in the original (zoomed, kept as printed)

- PDF 362: the exponent `n` alone in the first sum (see above).
- PDF 373, § 17·4: in the limit formula the numerator is `(−)^r (½z)^r` (p373c, p373g at
  900 dpi), although the term just above has `(½z)^{2r}`.
- PDF 380, § 17·8: the left side reads `O_n(z) = …` where the text speaks of O_n(t). Kept.
- PDF 382, example of § 17·82: `x + 2π arc cos(πx⁻¹) − 2(x² − π²)` has no exponent ½ on the
  last bracket, and the arc cos is "taken between 0 and π/3" (p382c, p382f). Both kept.
- PDF 388, Misc. Example 38: the third case is printed `W = 0  (a + b)² > c²`. The second case
  and Example 39 imply `c² > (a + b)²` (p388c).
- PDF 383: "Funktiontafeln" (Jahnke und Emde) is as printed.

## Faint or broken marks (kept at the sensible reading)

- PDF 373, § 17·5: in "where it is supposed that |arg z| < π" the modulus bars cannot be seen
  (p373e). They are kept, as on PDF 374, and a comment is in the file.
- PDF 373, § 17·4 Example 1: the m of the exponent `n^{−m}` is worn (p373d). Read as m.

## Other judgments

- **Small type.** The book sets remarks, examples and some whole articles (§§ 17·4, 17·82,
  17·9) in small type. This is marked with comments only, as ch16 does.
- **Examples in sections** are `example` elements (as in ch16), and their bracketed hints are
  further paragraphs inside them. The attributions "(Math. Trip. 1896.)" and the like stay in
  the text where they are printed.
- **Formulae (i)–(vi) of § 17·7** are set as indented paragraphs with run-over lines returning
  to the margin. Following the conventions, each is a `p` with its label as text, and the
  formula is a display.
- **Schlömilch's statement (PDF 382)** is italic with no heading. It is a `theorem` with no
  title (standing rule), so PreTeXt prints a heading the original does not.
- **The Corollary of § 17·3 (PDF 372)** is printed as a run-in "Corollary." in small type. It
  is a `corollary`.
- **Footnotes on headings** (§ 17·3 "Hankel's contour integral*", § 17·7 "argument*",
  § 17·8 "Neumann's expansion†") are hung on the first words of the section, with a comment
  (conventions).
- **Page reference** "see example 40, p. 377" (footnote, PDF 379): both "40" and "p. 377" are
  xrefs to ch17-example-40 (on printed p. 377).
- **Dotted leaders** before the labels (A)–(D) and (A), (B) are not kept.
- **Example 12 (PDF 385)**: the continued fraction is printed in the linear form
  a/(b −) c/(d −) …, and is kept in that form.
- Roman volume numbers in small capitals (xvi., lxvii.) are written as plain lower-case
  letters, as ch16 does: PreTeXt allows no `sc` in a footnote.

## References to other entries

- These are xrefs, to ch12, ch13, ch14, ch15, ch16 and ch11: § 12·1, 12·22, 13·6, 14·7, 15·2,
  15·22, 15·23, 15·33, 16·4, 16·11, 16·41 (and its example 2: ch16-example-relations-w-m-2),
  11·81, and Chapter xv.
- These are printed text with an `XREF` comment, because the chapters are not transcribed yet:
  § 3·32, 4·2, 4·7, 4·14, 4·44, 5·3, 5·4, 5·5, 5·6, 5·32, 6·1, 9·22, 9·24.

## Renumbered divisions

The articles § 17·1 … § 17·9 become sections 17.1 … 17.21, in order:

| printed | PreTeXt | xml:id |
|---|---|---|
| 17·1 | 17.1 | ch17-section-bessel-coefficients |
| 17·11 | 17.2 | ch17-section-differential-equation |
| 17·12 | 17.3 | ch17-section-connexion-w |
| 17·2 | 17.4 | ch17-section-general-order |
| 17·21 | 17.5 | ch17-section-recurrence |
| 17·211 | 17.6 | ch17-section-orders-differ-integer |
| 17·22 | 17.7 | ch17-section-zeros |
| 17·23 | 17.8 | ch17-section-bessel-integral |
| 17·231 | 17.9 | ch17-section-schlafli-integral |
| 17·24 | 17.10 | ch17-section-half-odd-order |
| 17·3 | 17.11 | ch17-section-hankel-contour |
| 17·4 | 17.12 | ch17-section-legendre-connexion |
| 17·5 | 17.13 | ch17-section-asymptotic |
| 17·6 | 17.14 | ch17-section-second-solution |
| 17·61 | 17.15 | ch17-section-ascending-series-y |
| 17·7 | 17.16 | ch17-section-imaginary-argument |
| 17·71 | 17.17 | ch17-section-modified-second-kind |
| 17·8 | 17.18 | ch17-section-neumann-expansion |
| 17·81 | 17.19 | ch17-section-neumann-proof |
| 17·82 | 17.20 | ch17-section-schlomilch-expansion |
| 17·9 | 17.21 | ch17-section-tabulation |

Miscellaneous Examples 1–50 are ch17-example-1 … ch17-example-50. The labelled displays are
ch17-eq-recurrence-A … D (§ 17·21) and ch17-eq-schlafli-A, B (§ 17·231).

## Conventions to add

- **ν / v**: Greek ν has a hooked left stroke and appears beside μ (PDF 384, Misc. Ex. 9).
  Italic v is rounded at the foot (PDF 384, Ex. 5).
- **Latin a paired with Greek β**: the book often prints a Latin a in pairs with β (PDF 385,
  389, 390). Go by the shape, not by the pairing.
- Write cosec and sech as `\mathrm{cosec}` and `\mathrm{sech}`, and "arc cosec" as
  `\mathrm{arc\ cosec}`; write "arc cos" as `\arccos`.
- Keep a continued fraction printed in the linear form a/(b −) c/(d −) … in that form.
- Roman volume numbers printed in small capitals are plain lower-case text (PreTeXt allows no
  `sc` in `fn`). This is ch16's practice too.
- Write the multiplication dot "2².1(n+1)" as `\,.\,` (as in ch16).

## Display count

I wrote each page with its close-ups open and set every formula printed on its own line as
an `md`. I did not make a separate tally of displays per page after writing, so a reviewer may
want to spot-check this. One display of several lines whose lines are printed side by side
(the § 17·8 example, `(n > 0)`) is one `md`.
