# Manifest: chapter VIII, Auxiliary formulas (ch8)

Printed pages 73-114, PDF pages 77-118. Source: the 150-dpi page images and zooms
(`transcription/entries/ch8/zoom/`); prose from the OCR text layer checked against the images;
all mathematics from the images.

## 1. Front matter

None. The chapter heading "VIII. AUXILIARY FORMULAS." (bold capitals) is on p. 73 (PDF 77),
below the running head "TRIGONOMETRIC FUNCTIONS." The entry ends at the foot of p. 114 (PDF 118);
the Tables part begins on p. 115 (PDF 119).

## 2. Divisions

| printed | title (as printed, small capitals) | page (PDF) | xml:id | PreTeXt number |
|---|---|---|---|---|
| A. | Trigonometric Functions | 73 (77) | ch8-section-a | 8.1 |
| B. | Hyperbolic Functions | 81 (85) | ch8-section-b | 8.2 |
| C. | Elliptic Functions | 84 (88) | ch8-section-c | 8.3 |
| D. | Bessel's Functions | 87 (91) | ch8-section-d | 8.4 |
| E. | Series and Products | 88 (92) | ch8-section-e | 8.5 |
| F. | Derivatives | 97 (101) | ch8-section-f | 8.6 |
| G. | Miscellaneous Formulas | 106 (110) | ch8-section-g | 8.7 |
| H. | Certain Constants | 109 (113) | ch8-section-h | 8.8 |
| I. | General Formulas of Integration | 110 (114) | ch8-section-i | 8.9 |
| J | Integrals Useful in the Theory of Alternating Currents | 111 (115) | ch8-section-j | 8.10 |

Section A has no printed subheads for plane trigonometry (p. 77), spherical trigonometry
(p. 77) or the antitrigonometric functions (pp. 79-80); only the running heads change and
introductory lines ("In any plane triangle,") are printed. These stay in section A.

## 3. Numbered items

Formulas 570-938, numbered through the book, each a display with `\tag{N}` and
`xml:id="ch8-eq-N"`, as in the earlier chapters. Exceptions:

- 574, 575 (p. 74): ruled tables; a paragraph "574." / "575." carries the id, followed by a bare `tabular`.
- 739 (p. 87), 859 (p. 99), 882 (p. 107), 891 (p. 108): numbered paragraphs of prose with a
  display; the number is written as text at the start of the paragraph, which carries the id.
- p. 83 (PDF 87): the formula between 698 and 700 is printed "799."; id `ch8-eq-699`, `\tag{799}`.
  The true 799 (p. 94) has id `ch8-eq-799`.
- p. 109 (PDF 113): the formula after 896 is printed "397."; id `ch8-eq-897`, `\tag{397}`.
- p. 85 (PDF 89): the number of 721 has not printed; supplied (`UNREADABLE` comment).
- Unnumbered: Stokes's Theorem (p. 108), a `theorem` titled "Stokes's Theorem", id `ch8-thm-stokes`.
- Unnumbered displays inside paragraphs: elliptic definitions (p. 84), the v integral (p. 85),
  Bernoulli/Euler relations (p. 90), logarithm base change (p. 91), spherical/cylindrical lists
  (pp. 101-103), Jacobian (pp. 104-105), normal derivatives (p. 106), constants (p. 109).

## 4. Numbering

Book-wide: the printed formula numbers are hand tags (`\tag{N}`), as chapters I-VII do.

## 5. Macros

Added to `docinfo/macros`: `\gd`, `\am`, `\sn`, `\cn`, `\dn`, `\tn` (operator names).
Reused: `\ctn`, `\versin`, `\ctnh`, `\sech`, `\csch`. "Δn u" written `\operatorname{\Delta n} u`.

## 6. Bibliography

None.

## 7. Figures and tables

No figures. Two ruled tables (574, 575) as bare `tabular`.

## 8. Render risks

`\operatorname{\Delta n}` (p. 84); `vmatrix` (pp. 104); `array` inside `\left\{ ... \right\}` (p. 113).

## 9. Unreadable

- PDF 89: number of formula 721 (supplied from the sequence).

## 10. Looks wrong in the original (kept as printed)

See notes.md, "What looks wrong in the original".

## 11. Judgments

See notes.md.
