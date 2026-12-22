# Notes: Chapter III, Irrational algebraic functions (ch3)

Printed pp. 16-30, PDF 20-34.  From the heading "III. Irrational Algebraic Functions" on
p. 16 to the last unnumbered identity on p. 30; Chapter IV begins on p. 31 (PDF 35).

## What was done

- Pass 1: every page image read; the OCR text (`./scan pagetext`) used only for the prose,
  since it is useless for the formulas.  Manifest in `manifest.md`.
- Pass 2: `source/entries/ch3.ptx`, every formula read from zooms (300 dpi for each block,
  600-1200 dpi for exponents, small fractions, primes and doubtful letters; zooms are in
  `zoom/`).  Layout follows ch2 exactly: each formula a `md` in its own `p`, with the book's
  number as `\tag{N}` and the id `ch3-eq-N` (on the first `mrow` of a display of several lines),
  preceded by `<!-- Original: formula N -->`.  Lines are broken where the page breaks them.
- Pass 3: `./scan validate` is clean, and every reference has its target.

Counts: 123 numbered formulas (91-213, none missing, none doubled); unnumbered displays:
the four substitutions z = ... in D (one `md`, p. 23), the β/k line in E (p. 27), seven
identities at the end (p. 30).  Footnotes: 3 `fn` elements (see below).  No figures, no tables.

## Renumbered divisions

| printed label | PreTeXt number | xml:id |
|---|---|---|
| A. Expressions Involving √(a + bx) | 3.1 | ch3-section-a |
| B. Expressions Involving Both √(a + bx) and √(a' + b'x) | 3.2 | ch3-section-b |
| C. Expressions Involving √(x² ± a²) and √(a² − x²) | 3.3 | ch3-section-c |
| D. Expressions Involving √(a + bx + cx²) | 3.4 | ch3-section-d |
| E. Expressions Involving Products of Powers of (a' + b'x) and √(a + bx + cx²) | 3.5 | ch3-section-e |

The chapter itself makes no reference to its sections.

## Footnotes (judgment for the reviewer)

- p. 20 (PDF 24): the asterisk is printed after 124, 126, 129 and 130, with a single note at the
  foot of the page (four log identities), which continues at the foot of p. 21 (PDF 25) with
  "log z = sinh⁻¹(...) = cosh⁻¹(...); tanh⁻¹ z = −i·tan⁻¹(zi)."  The note (`ch3-fn-note`) is
  attached at 124, and the marks at 126, 129, 130 are recorded in comments, per the standing
  rule for a mark printed more than once.  The continuation is in the same `fn`, with a
  page comment inside it.
- p. 21 (PDF 25): mark after 136; note "(See Note on pages 20-21.)" (`ch3-fn-136`), its
  "pages 20-21" an `xref` to `ch3-fn-note`.
- p. 22 (PDF 26): marks after 150, 154, 156; one note "(See Note on pages 20-21.)"
  (`ch3-fn-150`), attached at 150; the marks at 154 and 156 in comments.

## Looks wrong in the original (kept as printed; each confirmed on a zoom)

The superscript 3 and 8 of this face are distinct (an open 3 against a closed 8: compare
140 and 144, open, with 138, closed).  The exponents below print as a closed 8 where the
mathematics wants 3.  ch2 kept the same thing in its formula 61 as printed; so do I.  A
reviewer may want to decide for the whole book whether these are misprints or a filled 3.

- 93 (PDF 20): `\sqrt{(a + bx)^8}` (zoom p20-93exp).
- 135 (PDF 24): coefficient −⅛ (closed 8), where 134 has ⅓ with an open 3 (p24-135h, p24-134h).
- 136, first line (PDF 25): `\sqrt{(x^2 \pm a^2)^8}` (p25-136e1).
- 138 (PDF 25): denominator `\sqrt{(x^2 \pm a^2)^8}` (p25-138exp; compare p25-140exp).
- 143 (PDF 25): `\sqrt{(a^2 - x^2)^8}` on the left (p25-143e).
- 145 (PDF 25): first term `\sqrt{(a^2 - x^2)^8}` (p25-145exp).

Other places that look wrong:

- 118 (PDF 22): denominator (2m + 1)b, no prime on b (p22-118d).
- 146 (PDF 26): coefficient ±½ before the integral, with no a (p26-146b).
- 136 (PDF 25): the log term has + where the rest of the formula uses ±; kept.

## Letters settled by shape

- p. 23 (PDF 27), section D: in "z = √((x − β)/(a − x)), where α and β are the roots", the letter
  of the radicand's denominator is a slim, slanted italic *a*; the one in the words is the
  heavier, rounder α, matching β's weight (zoom p27-alphaline).  Transcribed by shape: `a - x`
  in the radicand, `\alpha` in the words.  The mathematics wants α in both.  **For the
  reviewer**: check whether the denominator should be read as α.

## Faint or broken marks (kept at the sensible reading, with a comment)

- 106 (PDF 21): the m of the last exponent m/2 is worn.
- 117 (PDF 22): the v of v^{m−1} in the second line looks like r.
- 144 (PDF 25): the final period is a faint dot.
- 184 (PDF 30): the b of the denominator bx is broken.
- 189 (PDF 30): a speck above the second integral sign, ignored.
- 211 (PDF 33): the minus of one v^{m−1} is broken.

Missing final periods, kept as printed: 93, 104, 139, 212, and the first identity on p. 30.
Lines that end without punctuation inside multi-line formulas (113, 117, 120-123, etc.) are as
printed.

## Conventions to add

- sech⁻¹ and csch⁻¹ (footnote, p. 20) are written `\operatorname{sech}^{-1}`,
  `\operatorname{csch}^{-1}`.  I added no macro, to avoid a clash if another entry defines
  `\sech`/`\csch`.  If the book adopts macros for them, this footnote should use them.
- Small numeric fractions as coefficients ½, ⅓, ⅛, 3/2 are `\tfrac`; in exponents
  (u^{n−½}, (a + bx)^{n/2}) they are `\frac`.  This follows ch2.
- The "where ..." line set under a formula, indented with it (107, 158), is a second `mrow`
  with `\text{where }`.  A "where ..." at the left margin (109, 194) is prose after the display.
- Each section title keeps the printed wording in title case ("Expressions Involving ..."),
  without letter or dash, as in ch2.

## Not done here

No HTML/PDF build (the worker's job).  No macros added to `main.ptx`.
