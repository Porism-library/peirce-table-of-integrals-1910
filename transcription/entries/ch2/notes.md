# Notes: ch2, II. Rational algebraic functions (printed pp. 5-15, PDF 9-19)

## What was done
- Read the OCR (`./scan pagetext 9 19`) and each page image once; all mathematics was read from
  `./scan zoom` at 300 dpi (bands p9a ... p19e), with doubtful places at 600-1200 dpi (zooms named
  after the formula, in `transcription/entries/ch2/zoom/`). The OCR of the formulas is useless and
  was not used; the prose was checked against the images.
- PDF 13 (printed p. 9, formulas 60-66) is set sideways; it was read from rotated zooms (p13-*).
- Wrote `source/entries/ch2.ptx`: four sections A-D, formulas 21-90 with hand labels `\tag{N}` and
  ids `ch2-eq-N` (the convention ch1 used and its review accepted), the unnumbered displays of
  pp. 13-15, and two footnotes (`ch2-fn-34`, `ch2-fn-48`).
- Display count per page matches the scan: PDF 9: 10, 10: 8, 11: 8, 12: 13, 13: 7, 14: 11, 15: 9,
  16: 2, 17: 4, 18: 7, 19: 8 (97 displays).
- Added macro `\ctnh` (`\operatorname{ctnh}`) to `source/main.ptx` for the footnote to formula 48.
- `./scan validate`: clean, every reference has its target.

## Renumbered divisions
| printed | PreTeXt | xml:id |
|---|---|---|
| A. Expressions Involving (a + bx) | Section 2.1 | ch2-section-a |
| B. Expressions Involving (a + bx^n) | Section 2.2 | ch2-section-b |
| C. Expressions Involving (a + bx + cx^2) | Section 2.3 | ch2-section-c |
| D. Rational Fractions | Section 2.4 | ch2-section-d |
No reference to these sections occurs inside ch2.

## For the reviewer to check
- **Formula 61, PDF 13 (zoom p13-exp2, 1200 dpi).** The exponent of the denominator prints with two
  closed loops, i.e. as 8: `a + bx^8`, where formula 60 has `bx^3` and both say "where bk^3 = a".
  The mathematics needs 3. Transcribed as printed (8), with a comment. If a reviewer reads the
  glyph as a filled-in 3, change it to `x^3`. This is the one reading that changes the mathematics.
- **Formula 66, PDF 13.** One left brace with four right-hand sides; written as one display
  holding `\left\{\begin{array}{ll} ... \end{array}\right.` (one `md`, not four `mrow`s, because
  the brace spans all four lines).
- **Formulas 62 and 63** are printed side by side on one line (PDF 13); transcribed as two displays.
- **Footnotes on 34 (PDF 10) and 48 (PDF 12).** The asterisk is printed after the formula, before
  its period; a footnote cannot sit inside math, so the `fn` follows the display in the same
  paragraph and its mark prints after the display. Each footnote is a formula, written as `<m>`
  with `\displaystyle`.
- **Section titles** keep the capitals of the small-caps heading ("Expressions Involving",
  "Rational Fractions"); the chapter title keeps the placeholder's sentence case, as ch1 did.
- **Multi-line formulas** (37, 38, 40-44, 77, 80, 83, 86-89, and the unnumbered ones on PDF 17-19)
  are `mrow`s aligned at the `=`, with the hand label on the first row, which carries the id.
  Parentheses and brackets that run over several lines are `\biggl( ... \biggr)` so each row is
  balanced; their printed size varies.

## Looks wrong in the original (kept as printed)
- Formula 61 (PDF 13): `bx^8` for `bx^3` (see above).
- PDF 18, partial-fraction expansion: the last numerator of the B line is printed `B^q`
  (superscript), where the A and C lines end in `A_p`, `C_r` (zoom p18-Bq, 900 dpi).
- Formula 89 (PDF 17) first form has `(bb' - 2ca')` where the other formulas write `2a'c`; same
  value, kept as printed.
- Formulas 49, 52, 67 (PDF 12, 14) and the second form of 87 (PDF 16) end without a period
  (confirmed on zooms p12-49end, p12-52end, p14-67end, p16-87end).

## Faint or broken marks (kept at their sensible reading, with a comment in the source)
- Formula 25 (PDF 9): the final period prints as a small broken mark like a "c"; read as a period.
- Formula 38 (PDF 10): specks after the first and third numerators are not punctuation.
- Formula 67 (PDF 14): the c of the last `2cx + b` is worn and looks like r; read as c.
- Formula 87 (PDF 16): a speck beside the minus of `(m - 2n + 1)`; a dot after the last `X^n`
  inside the closing parenthesis is a speck, not a period.
- PDF 19: specks under the + of `l + mx^n` and under the l of `l(ml - nk)`.

## Other reading decisions
- PDF 9 prose: `y ≡ a + bx, z ≡ (a + bx)/x` use ≡ (three bars, zoom p9a).
- PDF 19 identities: the first three use ≡, the two partial-fraction identities use =
  (zooms p19b-p19d, p19rel). The dot ending the first line of the second identity sits at the
  fraction bar: a multiplication dot `\cdot`, as in the first and third identities.
- PDF 19: the four-factor identity ends with a semicolon (zoom p19-semi, 900 dpi).
- φ written `\phi` (conventions); no α, ω, τ, or δ in this chapter. The a's are all the slim italic a.
- The space before a colon ("form :", "formulas :", "quantities :") is typography and is dropped.
- "where" and "and" printed at the left of a display line are prose before the display.

## Conventions to add
- `\ctnh` macro for the hyperbolic cotangent (`ctnh`), with `\ctnh^{-1}` for its inverse.
- A display of several lines with a hand label: `md` without id, the id on the first `mrow`
  (the schema refuses `mrow` inside an `md` that has an `xml:id`), `\tag{N}` on that row.
