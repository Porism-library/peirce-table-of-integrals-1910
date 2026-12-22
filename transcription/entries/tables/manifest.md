# Manifest: Tables (B. O. Peirce, *A Short Table of Integrals*, 1910)

Entry `tables`, an appendix kept as a `chapter` with the root id `tables`. It covers printed pages 115–151 (PDF 119–155). The entry before it is `ch8` (PDF 77–118) and the entry after it is `index` (PDF 156).

## 1. Front matter

None. The Tables have no heading of their own. "TABLES." is the running head from p. 115 on. The chapter title "Tables" comes from the job and the Page Index.

## 2. Divisions, in order

The original has no numbered divisions. Each table heading becomes a `section`. Headings that are repeated at the head of a continuation page are not made into new sections.

| Printed p. (PDF) | Original heading | xml:id |
|---|---|---|
| 115 (119) | INTERPOLATION. | `tables-interpolation` |
| 116–120 (120–124) | The Probability Integral | `tables-probability-integral` |
| 121 (125) | Values of the Complete Elliptic Integrals, K and E, … | `tables-complete-elliptic` |
| 122 (126) | Values of F(k, φ) … | `tables-elliptic-f` |
| 123 (127) | Values of E(k, φ) … | `tables-elliptic-e` |
| 124–127 (128–131) | Hyperbolic Functions | `tables-hyperbolic` |
| 127 (131) | The Values of e^{-x} … | `tables-exp-minus-x` |
| 128–129 (132–133) | The Common Logarithms of e^x and e^{-x} | `tables-log-exp` |
| 130–138 (134–142) | Five-Place Natural Logarithms | `tables-natural-logarithms` |
| 139 (143) | The Natural Logarithms (each increased by 10.) of Numbers between 0.00 and 0.99 | `tables-natural-log-fractions` |
| 139 (143) | The Natural Logarithms of Whole Numbers from 10 to 209 | `tables-natural-log-whole` |
| 140 (144) | The Common Logarithms of Γ(n) for Values of n between 1 and 2 | `tables-log-gamma` |
| 141 (145) | NATURAL TRIGONOMETRIC FUNCTIONS. | `tables-natural-trigonometric` |
| 142–143 (146–147) | Logarithms. (N = 10–99, with P. P.) | `tables-common-logarithms` |
| 144–145 (148–149) | Logarithms. (N = 100–199) | `tables-common-logarithms-100` |
| 146–150 (150–154) | Trigonometric Functions. | `tables-trigonometric-functions` |
| 151 (155) | Equivalents of Radians in Degrees, Minutes, and Seconds of Arc. | `tables-radians-to-degrees` |
| 151 (155) | The Values in Circular Measure of Angles which are given in Degrees and Minutes. | `tables-degrees-to-radians` |

## 3. Numbered items

There are none: the Tables number no formulas, tables or figures. All 39 `tabular`s sit directly in their sections, with no `table` wrapper and no number. The 17 displays are all unnumbered `md`s:

- p.115 interpolation: 2
- pp.116–120: the repeated head display on each page, plus the two series on p.120
- p.121: K and E
- p.125: sinh / cosh / tanh in terms of gd
- p.127: log sinh x
- p.140: Γ(n), and Γ(z+1) = zΓ(z)
- p.143: log π, log e
- and the others recorded in the source

## 4. Numbering scheme

Nothing is numbered in the original. PreTeXt will number the sections, which the original does not. This is noted for the reviewer.

## 5. Macros and notation

- The existing `\gd` is used. No macros were added to `main.ptx`.
- A barred characteristic is written `\bar{1}.9975`, and a characteristic of two or more figures `\overline{14}.…`.
- Degree, minute and second marks use `<degree/>`, `<prime/>` and `<dblprime/>`.
- Where the degree mark of a decimal degree stands over the decimal point, it is written `0<degree/>.0000`. This affects gd x on p.124 and radians to degrees on p.151.
- `\infty` is used where ∞ is printed.

## 6. Bibliography

There is none. Two works are named in notes, as `pubtitle`:
- Byerly's *Treatise on Fourier's Series* (p.124);
- J. M. Peirce's *Mathematical Tables* (p.142).

## 7. Figures and tables

There are no figures. Every table is a PreTeXt `tabular` (39 in all), with one tabular per printed page or block. Column numbers that are repeated at the foot of a table are kept as a final header row. The trigonometric tables (pp.141, 146–150) are read upward for the complementary angle, so their foot headings are kept as two header rows.

## 8. Render risks

- Large tabulars: the five-place logs have 12 columns, the four-place logs with P. P. have 16, and the trigonometric functions have 12 columns × 57 rows.
- `<prime/>` and `<dblprime/>` inside table cells.
- `\bar{1}` in narrow cells.

## 9. Unreadable

Nothing is unreadable. Broken or faint marks were supplied at their sensible reading, each with a comment; see notes.md.

## 10. What looks wrong in the original (kept as printed)

See the list in notes.md. Each item was confirmed on a zoom.

## 11. Judgments

See notes.md.

## 12. Advice for the authors

None. The book is a 1910 print.
