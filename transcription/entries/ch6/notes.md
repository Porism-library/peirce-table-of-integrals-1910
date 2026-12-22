# Notes: chapter VI, Miscellaneous definite integrals (ch6)

## What was done

- Pass 1: read PDF pages 66-69 (printed 62-65) with the OCR beside them; manifest in
  `manifest.md`.
- Pass 2: every formula read from zooms at 300 dpi (and 600 dpi where a mark was in doubt;
  zooms in `zoom/`). The OCR of these pages is nearly useless for the mathematics; the
  only prose (the footnote and the "if ..." phrases) was checked against the image.
  Formulas 480-523 are hand-labelled `\tag{N}` with ids `ch6-eq-N`, following ch5's form.
- Pass 3: `./scan validate` clean, every reference has its target.
- Display count matches the scan on every page (6, 13, 14, 12).

## Judgments for the reviewer

- **Footnote on the heading** (PDF 66): PreTeXt allows no footnote in a title, so the
  footnote is hung on formula 480's paragraph, after the display.
- **Gamma-function lines after 481** (PDF 66): four centred unnumbered lines, set as one
  unnumbered `md` with four `mrow`s in 481's paragraph; spacing between items on a line
  is `\quad`/`\qquad`.
- **Periods printed at mid-height** after fractions and radicals (482, 486, 487, 489,
  491, 493-499, 501, 508-512, 516, 520, 523; all pages): the book's period, set beside a
  fraction; transcribed as ".", as ch5 does.
- **485** (PDF 67): the mark between "sin x" and "cos mx" is printed low, like a comma
  (zoom p67b, 600 dpi); transcribed as the product dot `\cdot`, as in 488. Comment in file.
- **485** second line: aligned under the value 0 with `\phantom{{}={}}`, as the page sets it.
- **490** (PDF 67): the m of "m > 0" at the right is in a heavier, bold-looking face;
  transcribed as ordinary m.
- **501** (PDF 68): the i of the second upper limit πi has lost its dot; read as i.
- **483** last line: "for any value of n greater / than − 1." is broken over two lines
  at the right in the original; one line here.
- Flush-right conditions (490, 495, 497, 508, 523) are set after `\qquad` in the display.

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- **492** (PDF 67, zoom p67e, 600 dpi): "√π · =": a raised dot before the second "=".
- **497** (PDF 67, zoom p67h): the condition reads "a > 0", but the formula has n, no a.
- **519** (PDF 69, zoom p69b): "x^m log(1/x)^n": the exponent n stands on the bracket.

## Faint marks (kept at the sensible reading)

- PDF 66, second Gamma line: a speck above "1 − y" (zoom p66b): blemish, ignored.
- PDF 66, "Z(1) = − 0.577216.": the final mark is a period with a slight tail (zoom p66c).

## Conventions to add

- **≧**: the doubly underlined greater-than-or-equal sign, in the condition of formula
  523 ("a ≧ b", PDF 69, zoom p69d). Write `\geqq`. (The conventions file says no ≦ was
  found; this one exists.)
- **Gauss's Π**: Γ(z) = Π(z − 1) (PDF 66) is the capital Greek `\Pi`.
- **Apostrophe in French titles**: typed `'` (U+0027); the validator rejects U+2019.

## Renumbered divisions

None.

## Could not settle

Nothing.
