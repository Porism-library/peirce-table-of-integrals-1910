# Notes: ch5, V. Transcendental functions

Printed pages 35-61 (PDF 39-65): the whole chapter, formulas 236-479 and the five
unnumbered formulas after the rule at the foot of p. 61. It begins at its own heading at
the top of p. 35 and ends at the foot of p. 61; chapter VI begins on PDF 66.

## What was done

- Pass 1: each page image read with the OCR text (useless for the formulas); manifest in
  `manifest.md`.
- Pass 2: every formula read from 300-dpi zooms of each page in bands (`zoom/p39a` ...
  `zoom/p65d`), and every doubtful place at 600-900 dpi (named in the comments). Each
  formula is an `md` with `\tag{N}`, id `ch5-eq-N` and `<!-- Original: formula N -->`, as
  ch1-ch4. Page comments at each printed page, including inside the displays that cross a
  page (300, 358, 425).
- Pass 3: `./scan validate` clean; every reference has its target.

Displays: one `md` per formula (244 numbered) plus 5 unnumbered on p. 61: 249 `md` in the
file, which is every formula set on its own line. "where" clauses printed on their own line
after a formula are prose (`<m>`), as ch4 does; "where y = (cos x + i sin x)/ⁿ√cos nx" under
375 (PDF 55) is such a clause, with a built-up fraction, so it's an inline `\dfrac`.

Macros added to `main.ptx`: `\sech`, `\csch`.

## Cross-references

- "[See 247.]" (260, 264, 282, 285), "[See 241.]" (294, 299, 305, 309, 313), "see 239"
  (margin note at 300) and "[See 303 and 304.]" (p. 61) are `xref`s to `ch5-eq-N`,
  `text="custom"`, the printed number as link text. They are printed on the formula's line,
  at the right; they're written as text after the display, since an `md` can't hold an `xref`.
- "[See 651.]" (239, PDF 39) points into chapter VIII: written as printed with
  `<!-- XREF: formula 651, chapter VIII (ch8) -->`.
- "[See page 61.]" after 319 (PDF 48) is an `xref` to `ch5-eq-p61-linear` (the integral of
  (l + m cos x + n sin x)/(a + b cos x + c sin x), the one on p. 61 that 319 relates to);
  the vertical marginal "[See page 61.]" beside 359-361 (PDF 53) goes to
  `ch5-eq-p61-sin-sin`. A reviewer may prefer other targets on that page.

## Marginal notes (judgment)

- PDF 45: "[For the interpretation of these antitrigonometric functions in any doubtful
  case, see 239.]" is printed vertically in the left margin beside the alternatives of 300.
  Read at 900 dpi ("239"). It's placed as text after the whole of 300, with a comment.
- PDF 53: "[See page 61.]" is printed vertically in the right margin beside 359-361; it's
  placed after 361.
- PDF 65: "[See 303 and 304.]" stands at the right on the line after the "where b = q·cos δ
  ..." clause, beside the first line of the sin(mx + a)·sin(nx + b) integral. I attached it
  to the preceding formula (the integral that reduces to 303/304 through Z = a + q cos z).

## Unreadable (supplied)

- 290, PDF 44: the exponent digit in the last denominator of the first line is broken and
  the bar over it bent (zooms p44-290, p44-290b): "cos^{n-" and a fragment. Supplied as 2
  (forced by the reduction and by "sec^{n-2}" on the next line), with an UNREADABLE comment.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- 250, PDF 40: ", dx," follows the last fraction (zoom p40b).
- 357, PDF 52: numerator "cos^{n-1} x (nx cos x − (m − 2) cos x)"; one expects nx sin x
  (zoom p52-357, 600 dpi).
- 425, PDF 59: "sin^{mx} x" in the first line of the right side (zoom p59-425a) and
  "cos^{m-1} x" in the second (zoom p59-425c); one expects sin^m x and cos^{n-1} x.
- 439, PDF 61: the last term's exponent is 5 (flat-topped, unlike the round-topped 3 beside
  it; zoom p61-439, 800 dpi); one expects 3.
- 281, PDF 44: the number is printed "281" with no period (only in the label; the tag is
  281).

## Faint or broken marks (kept at their sensible reading, with a comment)

- 298, PDF 45: the mark after "tan θ)" read as a comma.
- 314, PDF 48: a small curved mark before 1/(a² sin β), below the fraction bar level; not
  a minus by its shape (zoom p48-314or, 800 dpi), and not transcribed. A minus would
  change the sign; the shape and the mathematics both say there is none. Worth a look.
- 320, PDF 49: speck before the c of 1/c; no period at the end.
- 326, PDF 49: faint final period kept. 327: no final period; speck after b² ignored.
- 362, PDF 53: faint minus, read as minus.
- 379, 436: no final period (printed so).
- 412, PDF 58: the period after the number is broken; the final period is faint.
- 417, PDF 58: the final mark is faint and broken, read as a period as in 418.
- 420, PDF 59: a speck under "a cos bx" ignored.
- 437, PDF 61: the plus in the exponent m + 1 is broken (zoom p61-437b), read as plus.
- 452, PDF 63: faint minus before (n − 1)/n, read as minus.
- 470, PDF 64: after the bracket at the end of the first line, a semicolon with a faint
  upper dot (zoom p64-470end3).
- Reader's pencil marks on PDF 57 and 58 (formulas above the running head and beside 409)
  are not transcribed.

## Glyph judgments for the reviewer

- a / α (conventions: α heavy, round, upright). Read as α: 299 (as the conventions say);
  314 "2ab sin α", "sin(α ∓ x)", "cos α" (but "a/b" is Latin) (PDF 48, zooms p48-314b,
  p48-314c); 318 "d(x − α)", "cos(x − α)", "r cos α", "r sin α" (the first letter in the
  bracket is Latin a) (PDF 48, p48-318a, p48-318b); 470-472 every letter after
  cosh/csch/cos/csc/tanh/tan and in (x ± α) (PDF 64, p64-470a, p64-471, p64-472). Everything
  else is Latin a (e.g. 239, 298, 319, 376-379, p. 61 "(mx + a)").
- δ in the p. 61 formula with Z = a + q cos z is the upright δ glyph (zoom p65-delta), not ∂.
- 319, PDF 48: the radicals over (b² + c²) in the denominators are printed short (no
  vinculum, zooms p48-319d1, p48-319d2): read as √(b² + c²) only.
- 406, 407: "2.1" with a baseline period, as printed.

## Layout choices

- Multi-line formulas follow ch4: the left side alone on the first row with the tag when the
  page sets it so; continuation rows begin with `\amp`. In 259 the differentials and
  "where" clauses are flush left on the page; here they're rows of the same display.
- Brackets and braces split across rows use `\left[ ... \right.` / `\left. ... \right]`.
- The two short centred rules (after 259, after 479) are recorded in comments only.

## Renumbered divisions

None.

## Conventions to add

- `\sech`, `\csch` as `\operatorname` macros (added to main.ptx).
- A bracketed reference printed on a formula's line ("[See 247.]") is set as text right
  after the `md`, inside the same `p`, as an `xref` with `text="custom"`.
- A marginal note printed vertically beside formulas is set as text after the formula it
  stands beside, with a comment saying where the page prints it.
- Unnumbered formulas: ids `ch5-eq-p61-<description>` (following ch4's
  `chN-eq-<description>`).
