# Notes: List of authors quoted (printed pp. 541–544, PDF 553–556)

## What was done
- Read the skill, scans.md, pitfalls.md and the book's conventions.md.
- Words from `./scan pagetext 553 556`, compared with the library's second OCR reading
  (`transcription/library.txt`), and every column read on 300-dpi zooms (and 600-dpi zooms
  where a mark was in doubt). Italic initials were identified on the zooms, entry by entry.
- Wrote `source/entries/list-of-authors.ptx`: the head-note as a paragraph, then one
  `ul marker=""` per initial letter, each inside its own `p`, one `li` per author entry.
  Page comments at pp. 541–544. Comments mark where the print moves to the right-hand column.
- `./scan validate`: clean; every reference has its target.

## Structure decisions (for the reviewer)
- The list is structured as unmarked lists grouped by initial letter, mirroring the blank
  lines between letter groups. Two columns are not reproduced.
- **Page numbers are plain text, not `xref`s.** The several hundred page numbers point into
  every entry of the book, and most targets have no `xml:id`; linking them belongs with the
  general index's treatment, if at all. Raise with the book's reviewers if links are wanted.
- "Thomson, Sir William, *see* Kelvin" (PDF 556): "Kelvin" is an `xref` to the Kelvin
  entry (`list-of-authors-kelvin`), the only `xml:id` added. "see" is italic in the print (`em`).
- Rarely used initials in italic are `em` (head-note's own explanation). Where only some
  initials of a name are italic, only those are wrapped, e.g. "Störmer, *F.* C. *M.*".
- Apostrophes typed as ASCII ' (PreTeXt's validator rejects U+2019): D'Alembert, I'A.
- Dates in the Bernoulli entries use `<ndash/>` (printed en dash).

## OCR errors corrected from the image (not misprints)
Bromwich "T'a" → I'A.; Aldis W. S.; Airey J. R.; Borel É.; Burnside W. S.; Chapman S.;
Klein 203 (not 208); Kneser J. C. C. A. (library: G); Dirichlet 50 (library: 60);
Euler 335; Laguerre 335; Stieltjes 335; Hill, G. W. 410 (pagetext: 4110); Merz 529;
Hobson E. W.; Kummer E. E.; Jamet *E.* V.; Jeffery; Hočevar; Ježek; Kalähne; Malmstén;
Mittag-Leffler; Müller; Fürstenau; Saalschütz; Schlömilch O. *X.*; Schönholzer;
Ravut L.; Ramanujan S.; Mangeot S.; Pincherle S.; Fuchs *I.* L.; Fredholm *E.* I.;
Transon A. É. L.; Ssónin.

## Marks kept at their sensible reading (do not change the sense)
- PDF 553, "Bôcher, M ,": no full stop is printed after M; transcribed as printed, "M,"
  (comment in file). The only true irregularity found.
- PDF 553, "Bolzano, B.,": a speck above the comma, not transcribed.
- PDF 553, "Brouncker, William (Viscount)": a speck above "William", ignored.
- PDF 554, "Glaisher, J. W. L., … 500. 502": the mark after 500 looks like a full stop
  (tail of comma worn?); read as a comma (comment in file).
- PDF 555, "Papperitz, *J.*· E.": the full stop after J is printed raised; read as a full stop.
- PDF 554, "Hermite … 327": a speck on the 3; ignored.
- PDF 553, Bromwich "I'A.": the A is a small capital in the print; written as a capital A
  (PreTeXt has no small-capital markup; comment in file).

## Spellings kept as printed (not misprints of the transcription)
Burmann (no umlaut), Féjer, Bjö- (Björling), Cesàro, Levi-Cività, Bridgeman,
Liapounoff, Schlesinger, Sonine (Sonin, Ssónin), Dolbnia (Dolbnja, Iwan),
Lalesco (Lalescu), Leibniz (Leibnitz), Fagnano "(Il Marchese) … di", "Cauchy, (Baron)",
"Zach, (Freiherr)".

## Renumbered divisions
- None.

## Conventions to add
- An index-like list of names (author list): one unmarked `ul` per initial letter, each in
  its own `p`; italic initials as `em`; page numbers as plain text; ASCII apostrophe.

## Unreadable
- Nothing.
