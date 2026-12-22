# Notes: Tables (printed pp. 115–151, PDF 119–155)

## What was done

- **Pass 1.** I surveyed all 37 pages with `./scan pagetext` and zooms. The manifest is in `manifest.md`.
- **Pass 2.** I wrote `source/entries/tables.ptx` page by page.
  - Every printed page has a `<!-- page N (PDF M) -->` comment where it begins.
  - Every value was read from zooms at 330 dpi (800 dpi for suspect entries), not from the OCR. The OCR confuses 3/5/6/8 throughout.
  - Values were checked by the smoothness of the differences between successive entries. In the trigonometric tables they were also checked by:
    - log cot = 10 − log tan, for every row;
    - log tan = log sin − log cos, on samples;
    - radians plus the complementary radians = 1.5708.
- **Pass 3.** `./scan validate` is clean. Nothing was built.
- No macros were added to `source/main.ptx`, and no assets were made because the entry has no figures.

## Divisions (no renumbering in the original)

The original has no numbered divisions. Each table heading became a `section` with a `tables-` id; the list is in the manifest. PreTeXt will number these sections, though the original does not. If the series has a convention for unnumbered appendix sections, it should be applied.

There are two sections titled "Logarithms":
- `tables-common-logarithms`: pp. 142–143, N = 10–99, with proportional parts;
- `tables-common-logarithms-100`: pp. 144–145, N = 100–199, with a column 10.

Both carry the same heading in the original. I kept them separate because their layouts differ.

## What looks wrong in the original (kept as printed, each with a comment)

| Printed p. (PDF) | Where | Printed | Expected |
|---|---|---|---|
| 116 (120) | x = 0.01, column 5 | 01792 | 01692 |
| 116 (120) | x = 0.29, column 1 | 31922 | 31932 |
| 120 (124) | semiconvergent series | e^{-x} | e^{-x²} |
| 126 (130) | third block | 2.38 printed twice | the second should be 2.39 |
| 126 (130) | 1.96, l cosh | .5687 | .5587 |
| 130 (134) | 1.09, column 9 | 9430 | 9440 |
| 130 (134) | 1.20, column 9 | 9979 | 8979 |
| 130 (134) | 1.29, column 5 | 5811 | 5851 |
| 130 (134) | 1.42, column 8 | 5677 | 5627 |
| 130 (134) | 1.43, column 8 | 6335 | 6325 |
| 133 (137) | 2.78, column 9 | 2588 | 2568 |
| 134 (138) | 3.12, column 6 | 3955 | 3975 |
| 135 (139) | 3.98, column 1 | 8143 | 8153 |
| 139 (143) | log_e 15 (row 1, column 5) | 7080 | 7081 (2.708050 rounds up); off by one in the last place |
| 140 (144) | Γ(z+1) = z·Γ(z) | condition "z > 1" | it holds for z > 0; as printed |

## Broken or faint marks, supplied at their sensible reading (each with a comment)

- p.116, 0.04 column 6: 05187.
- p.124, .32 e^x: 1.3771 (damaged 3).
- p.125: the .60 sinh has no decimal point (read .6367), and the 1 of the .99 cosh is broken.
- p.127: "2 90" has no point; read 2.90.
- p.128: 0.0001737178 is broken.
- p.129: the bars over 9 (row 20) and 87 (row 200) are printed low.
- p.129: the mark after "Note" is read as a colon.
- p.137: 4.93 column 1 is read 9554, and 4.96 column 7 is read 0282.
- p.139: in row 17, column 1 (1417), the 4 is broken.
- p.144, 101 column 1: 0048, whose 8 is broken at the left and looks like a 3. Log 1011 = 0.00475 confirms 0048.
- p.146:
  - 6°10′ Sines Nat.: .1074 has no point.
  - 3°30′ Cot Nat.: the point of 16.350 is blotted like a comma.
- p.148, 21°00′ Cot Nat.: 2.6051 has no point.
- p.149:
  - 27°30′ Tan Log.: the point of .7165 is printed like a comma.
  - 35°50′ Sin Log.: .7675 has no point.
- p.151, 100°: the 1 of 1.7453 is broken.

## Not the book's

- On p.141 (PDF 145), the row for 37° is circled and struck through in pencil. This is not transcribed, but a comment notes it.
- On p.140, there are stray dots after 1.9629 and after 1.97.

## Judgments for the reviewer

1. **Repeated headings.** A heading repeated at the head of a continuation page (natural logarithms, logarithms, trigonometric functions) is not repeated as a section. A comment marks it. Head displays repeated on each page (the probability integral) are kept, with comments.
2. **p.119 (PDF 123).** The two side-by-side tables became one 12-column tabular.
3. **Degree mark over the decimal point.** gd x (p.124) and the radians table (p.151) print the degree mark of a decimal degree over the point; I wrote `0<degree/>.0000`. Seconds with tenths are written `20<dblprime/>.6`, as printed.
4. **D column, p.133.** The 2.50 entry was given 40, though its alignment is ambiguous.
5. **Plain text for typography.** "Note." in small capitals is set as plain text, and small-capital column headings are set in title case, each with a comment. "Inf." in heavier type (p.122) is commented.
6. **Header layout.** The φ header (pp.122–123) spans both header rows by an empty cell, because PreTeXt has no rowspan. Likewise "P. P." (pp.142–143) spans its five sub-columns with a colspan, and N/0–9 stand over an empty second header row.
7. **Proportional parts (pp.142–143).** These are printed as one string per row ("4. 8.12.17.21"). Each figure became its own column under the headings 1.–5.
8. **Row grouping.**
   - Groups of five rows: separated by rules (`bottom="minor"`) where the original has rules (natural trig, four-place logs), but not where it has only space (probability integral).
   - Trigonometric functions: rows grouped by degree with space only, so no rules.
9. **Five-place natural logarithms.**
   - The split leading figures are written with a space ("0.0 0000").
   - The asterisk entries are kept ("*0075").
   - The repeated column numbers at the foot are kept as a final header row.
10. **Log columns of the trig tables.** The abbreviated entries that start with the point (".7648") are kept as printed.
11. **Notes.**
    - p.139: "Note :", with the spaced colon as printed.
    - p.143: the bold note on log π and log e is an `md`.
    - p.142: the note naming J. M. Peirce's *Mathematical Tables* (printed in roman) uses `pubtitle`.

## Conventions to add to `transcription/conventions.md`

- **Degree mark over a decimal point.** Write `N<degree/>.dddd`, with the decimal degree as printed, e.g. `0<degree/>.005730`.
- **Minutes and seconds.** Write `<prime/>` and `<dblprime/>`, with tenths of a second after the second mark: `20<dblprime/>.6`.
- **Negative characteristics.** Write `\bar{1}.dddd`; a characteristic of more than one figure is `\overline{14}.dddd`.
- **Tables continued over several pages.** Use one tabular per page in a single section, with a comment for the repeated heading.

## Outside my remit

`source/main.ptx` labels this entry with the comment "Original: Tables, printed pages 121" (line 56). The Tables actually begin on p.115 (PDF 119), where INTERPOLATION opens. The person responsible for `main.ptx` should correct this.

## Counts

| Item | Count |
|---|---|
| sections | 18 |
| tabulars | 39 |
| `md` displays | 17 |
| figures | 0 |
| cross-references | 0 |
