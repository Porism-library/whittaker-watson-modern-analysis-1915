# Notes: Preface (entry `preface`, PDF 9-10, printed [v]-[vi])

## What was done
- Pass 1: read PDF 9 and 10; manifest in `manifest.md`. PDF 10 ([vi]) is blank, with only show-through from PDF 9.
- Pass 2: text from `./scan pagetext 9 10`, checked against three zooms of PDF 9 at 270 dpi, covering every line, and one 600-dpi zoom (the initials "C. E."). The OCR errors fixed were the stray "_" before "cooperation" and "E," in "C. E. Winn" (see below). Written to `source/entries/preface.ptx`, with the page comments `<!-- page [v] (PDF 9) -->` and a comment marking [vi] (PDF 10) as blank.
- Pass 3: `./scan validate`: clean, and every reference has its target.

## Contents
- Four paragraphs, the signature and the date. No mathematics, displays, footnotes, figures or cross-references (`xref`). Displays: 0 on the page, 0 in the file.
- Italics: the three book titles, each written as `<pubtitle>`, and "July" in the date, written as `<em>`.

## Judgments for the reviewer
- PDF 9, paragraph 4, line 2: the point after the "E" of "Mr C. E. Winn" is faint and has a slight tail. It could be a small comma; the OCR read it as one. It is kept as a full stop, like the other initials, with a comment. It does not change the meaning.
- PDF 9: the signature "E. T. WHITTAKER." is set at the right and is in full capitals, kept as printed. It is a plain `p`, because PreTeXt's `preface` has no signature element. "*July* 1915", set below it at the left, is a second `p`. The visual placement is lost.
- PDF 9: the opening "WHEN" is in small capitals. It is written as "When", ordinary case.
- Hyphenated words: "title-page", "proof-sheets" and "Zeta-Function" are hyphenated in mid-line, so the hyphens are kept. No word is broken at a line end.

## Looks wrong in the original
- Nothing.

## Unreadable
- Nothing.

## Renumbered divisions
- None.

## Conventions to add
- Front-matter signature: write the name and date as plain paragraphs after the text, keeping the printed case, with a comment on their printed placement. (This entry only; other prefaces in the series might follow it.)
