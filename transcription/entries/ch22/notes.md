# Notes: Chapter XXII, The Jacobian elliptic functions (ch22)

Entry: `source/entries/ch22.ptx`, printed pages 484–528, PDF 496–540. Validation of the whole
book (`./scan validate`): clean, every reference has its target.

## What was done

- Read the job, the skill (SKILL.md, scans.md, pitfalls.md, identifiers.md, block-classes.md),
  `transcription/conventions.md`, and the finished ch17 (with its notes and review) for the
  house style. I followed it: every numbered article is a `section` of the chapter; examples
  inside sections are `example`; the Miscellaneous Examples are an `exercises`; the
  References are raw `biblio`; small type is marked with a comment; hand labels are `\tag{}`.
- Pass 1: manifest in `manifest.md` (divisions with ids, numbered items, macros).
- Pass 2: I looked at every page image, then read the mathematics from 300-dpi zooms (and
  600–1200 dpi zooms for doubtful glyphs). The zooms are in `zoom/`. The prose comes from the
  OCR text layer, checked against the image.
- Pass 3: `./scan validate` is clean. I did not build HTML or PDF, as the job says.
- Macros added to `source/main.ptx`: `\sn`, `\cn`, `\dn` (each an `\operatorname`). Glaisher's
  other quotients (ns, nc, nd, sc, sd, cd, cs, ds, dc), am, sinam, cosam, tanam, tn,
  sin lemn, cos lemn and arc tan are written as `\operatorname{...}` in place.
- No figures in the chapter. There is one table (the sign scheme of § 22·72 Example 1, PDF 521),
  written as a `tabular` like the one in ch10.
- The page reference "See the note on p. 505" (footnote, PDF 496) is an `xref` to the
  paragraph `ch22-abel-note` (the bracketed Note of § 22·7, PDF 517).

## Renumbered divisions

PreTeXt numbers the 41 articles in sequence as sections 22.1–22.41. Every reference to them in
this entry is an `xref` with the printed label as custom text.

| printed | PreTeXt | xml:id |
|---|---|---|
| § 22·1 | 22.1 | ch22-section-two-simple-poles |
| § 22·11 | 22.2 | ch22-section-jacobian-functions |
| § 22·12 | 22.3 | ch22-section-simple-properties |
| § 22·121 | 22.4 | ch22-section-complementary-modulus |
| § 22·122 | 22.5 | ch22-section-glaisher-notation |
| § 22·2 | 22.6 | ch22-section-addition-sn |
| § 22·21 | 22.7 | ch22-section-addition-cn-dn |
| § 22·3 | 22.8 | ch22-section-constant-k |
| § 22·301 | 22.9 | ch22-section-k-in-terms-of-k |
| § 22·302 | 22.10 | ch22-section-equivalence-k |
| § 22·31 | 22.11 | ch22-section-periodic-k |
| § 22·32 | 22.12 | ch22-section-constant-k-prime |
| § 22·33 | 22.13 | ch22-section-periodic-k-ik |
| § 22·34 | 22.14 | ch22-section-periodic-ik |
| § 22·341 | 22.15 | ch22-section-behaviour-origin |
| § 22·35 | 22.16 | ch22-section-general-description |
| § 22·351 | 22.17 | ch22-section-weierstrass-connexion |
| § 22·4 | 22.18 | ch22-section-imaginary-transformation |
| § 22·41 | 22.19 | ch22-section-imaginary-theta |
| § 22·42 | 22.20 | ch22-section-landen |
| § 22·421 | 22.21 | ch22-section-transformations |
| § 22·5 | 22.22 | ch22-section-infinite-products |
| § 22·6 | 22.23 | ch22-section-fourier-series |
| § 22·61 | 22.24 | ch22-section-fourier-reciprocals |
| § 22·7 | 22.25 | ch22-section-elliptic-integrals |
| § 22·71 | 22.26 | ch22-section-quartic-squares |
| § 22·72 | 22.27 | ch22-section-three-kinds |
| § 22·73 | 22.28 | ch22-section-second-kind |
| § 22·731 | 22.29 | ch22-section-zeta-function |
| § 22·732 | 22.30 | ch22-section-addition-e-z |
| § 22·733 | 22.31 | ch22-section-imaginary-z |
| § 22·734 | 22.32 | ch22-section-imaginary-e |
| § 22·735 | 22.33 | ch22-section-legendre-relation |
| § 22·736 | 22.34 | ch22-section-complete-integrals |
| § 22·737 | 22.35 | ch22-section-small-k |
| § 22·74 | 22.36 | ch22-section-third-kind |
| § 22·741 | 22.37 | ch22-section-dynamical-application |
| § 22·8 | 22.38 | ch22-section-lemniscate |
| § 22·81 | 22.39 | ch22-section-special-values |
| § 22·82 | 22.40 | ch22-section-geometrical-illustration |

(References: `ch22-references`; Miscellaneous Examples 1–60: `ch22-example-1` … `ch22-example-60`.)

Hand-labelled displays: (A), (B), (C), (I)–(IV) of § 22·11 (`ch22-eq-A` … `ch22-eq-IV`) and
(A) of § 22·42 (`ch22-eq-landen-A`).

## For the reviewer: readings that change the mathematics

1. **PDF 511, § 22·4, the display after "Then".** A reader's pencil is on both lines (zooms
   p511a, p511e, p511f). In `dt = ? (1 − t₁²)^{−3/2} i dt₁` a glyph after "=" is struck
   through, and I cannot read what is under the stroke. In the second line the pencil has
   added a left bracket before `1 − k²t²`, a right bracket and an exponent ½ after it, and
   perhaps the upright stroke that makes the sign before the right-hand exponent ½ a "+".
   I transcribed the line as the mathematics requires, `(1 − k²t²)^{½} = (1 − k′²t₁²)^{½} (1 − t₁²)^{−½}`,
   with nothing for the struck glyph, and kept an UNREADABLE comment. **A person with a clean
   copy should settle what is printed.**
2. **PDF 506, § 22·32, `ds/dt = k′²t/(1 − k′²t²)^{3/2}`.** The numerator of the exponent is
   broken in the print (zoom p506e, 800 dpi). The mathematics forces 3/2, which I supplied,
   with an UNREADABLE comment.
3. **PDF 537, Misc. Example 35, `{(1 + k′)^{¼} − 1}/k′^{3/2}`.** At 1200 dpi (p537i) the
   denominator of the first exponent is angular, like the 4 of the upper limit ¼K. It is
   not like the 2 of k′^{3/2}. So I read ¼ and kept it as printed. But at k′ = 1 the integral
   is tan(π/8) = 2^{½} − 1, which needs ½. Either the print has a misprint, or a damaged 2
   looks like a 4. **Please check.**
4. **PDF 510, footnote to § 22·351.** It prints "−¼Σe₂e₃ and ¼e₁e₂e₃" (zoom p510i, 975 dpi),
   where the values of g₂, g₃ are −4Σe₂e₃ and 4e₁e₂e₃. Kept as printed, with a comment.

## Looks wrong in the original (zoomed, kept as printed)

- PDF 509, § 22·341, italic statement: "the functions sn v, cn v, dn v" with v, where the
  rest of the section uses u (zoom p509b).
- PDF 522, § 22·73: "double poles at the points 2mK + (2n + 1) iK", with no prime on K
  (zoom p522c, 800 dpi).
- PDF 499, § 22·122 example: the lower limit "dc u" with upper limit 1 (as printed).
- Item 4 above (¼ for 4), and perhaps item 3.

## Glyph decisions (no question for a person unless noted)

- **α beside β in the small type**, written `\alpha`: PDF 500–501 (u + v = α, main type,
  clearly α); § 22·72 Examples 5, 6 (PDF 521–522); § 22·81 (PDF 531, "α(α²+β²)^{−½}",
  α² = 2√3 − 3); Misc. Ex. 38 (PDF 537); Misc. Ex. 46 (PDF 538, "When α > x > β > γ" and the
  integrands). In each place the letter is the squat, heavy small-type letter of the same weight
  as β, which conventions.md calls α. In Ex. 46 the letter inside "(α − t)" looks lighter than
  in "When α > …", but it is the same quantity. **The reviewer may want to confirm Ex. 46 and
  the g₂ line of § 22·72 Ex. 5, where one occurrence (−α²β²) prints lighter.**
- **Latin a**: the parameter a of § 22·74 (ν = −k² sn² a), § 22·302 (∫₀^a, PDF 504),
  § 22·351 (the constant a, PDF 510), Misc. Ex. 28 (PDF 536), the means a₁, b₁ of a and b in
  Misc. Ex. 46, and Misc. Ex. 58.
- **ν (Greek nu)**, § 22·74 (PDF 527): "α, β, ν are constants", "ν = −k² sn² a". The glyph has
  the pointed foot and hooked left stroke of ν, and the text uses it next to α and β. Written
  `\nu`. conventions.md asks for a reviewer when ν is met.
- **Upright Z, H, Π, Θ**: Jacobi's Zeta function Z(u) is an upright capital, written
  `\mathrm{Z}`. Jacobi's Eta function H (PDF 524) is written `\mathrm{H}`. Θ is `\Theta` and
  Π is `\Pi`. The Weierstrassian ζ (Misc. Ex. 47) is `\zeta`.
- **ϖ** (the lemniscate constant, § 22·8) is `\varpi`.
- **≠**, printed as an equals sign with an upright stroke through it (N ≠ 0, PDF 520;
  u ≠ 0, PDF 525): written `\neq`.
- **⩽, ⩾**: slanted in every place zoomed (PDF 497, 504, 527). All other relation signs are
  plain < and >.
- **Faint marks**: PDF 514, § 22·5 Ex. 3: the letter in "|I(x)|" is faint. It is read as x
  (comment). PDF 533, Misc. Ex. 4: the faint v in `cn(u + v)` looks like r, and it is read as v.
  PDF 509: a speck after "1" in "1/ku" is ignored.
- Specks before many "Example" headings, and dots in the margins, are marks on the scan. They
  are not transcribed.

## Markup judgments

- **Small type.** Each passage in small type has a comment. Whole sections in small type:
  § 22·302, § 22·351, § 22·421, § 22·741, § 22·81 and § 22·82. Parts in small type: the
  bracketed notes, the examples, the end of § 22·5 from "There are twenty-four", part of
  § 22·32 (PDF 507), and part of § 22·737 (PDF 527).
- **Footnote marks on headings** (§§ 22·122, 22·33, 22·4, 22·42, 22·5, 22·6, 22·73, 22·733,
  22·735, 22·74): each footnote is hung on the first words of the section, with a comment, as
  conventions.md asks. In §§ 22·122, 22·33 and 22·42 it sits a few words later, at the end of
  the first phrase.
- **Displays inside footnotes** (PDF 500 ‡, PDF 519 †, PDF 524 †, PDF 529 *): PreTeXt allows
  no `md` or list in an `fn`, so these are written inline, with a comment.
- **§ 22·71 italic statement** ("any quartic … can be expressed in the form …"): it is part of
  a running sentence ("It will now be shewn that …"), not a free-standing theorem. It is kept
  as `em` in the paragraph, not a `theorem`.
- **Paired systems** in §§ 22·33 and 22·34 (two braced columns of three formulae): written as
  two `aligned` blocks with left braces in one `mrow`.
- **Determinants** (Misc. Ex. 21, 26): `vmatrix`.
- **Decimals** (PDF 529 footnote): `1{\cdot}85407468\ldots`, as in the appendix.
- The examples that follow a section's text are attributed to that section (for example,
  the three examples on PDF 505 belong to § 22·302).

## References to other entries (XREF comments)

ch20 (§§ 20·12, 20·13, 20·312, 20·411, 20·6); ch21 (§§ 21·2, 21·3, 21·51, 21·52, 21·6, 21·61,
21·7–21·712, 21·73; Misc. Examples 1, 3 (pp. 480, 481), 19); ch3 § 3·34; ch4 §§ 4·2, 4·7; ch6 § 6·1;
ch9 §§ 9·22, 9·31; ch14 Misc. Examples 12 (p. 292) and 21 (p. 293); ch10 p. 199 (Lamé's
equation). Whole chapters cited ("Chapter xx", "xxi", "xiv") are `xref`s to the entry ids.

## Conventions to add

- `=|=` (not-equal with an upright stroke) → `\neq`.
- Jacobi's Z(u), H(u) → `\mathrm{Z}`, `\mathrm{H}`; Θ(u) → `\Theta`; Π(u, a) → `\Pi`.
- Lemniscate constant ϖ → `\varpi`.
- ν in § 22·74 → `\nu` (to be confirmed with the ν rule asked for in ch17).
- Jacobian functions: macros `\sn`, `\cn`, `\dn`; the other Glaisher quotients, `am`,
  `sin lemn`, `cos lemn`, `arc tan` → `\operatorname{...}`.
