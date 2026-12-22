# Notes: ch4, IV. Miscellaneous algebraic expressions

Printed pages 31-34 (PDF 35-38). The whole chapter: formulas 214-235, the prose paragraph
on pp. 32-33, and the two unnumbered integrals of 1/(x^4 ± a^4) at the foot of p. 34. It
begins at its own heading at the top of p. 31 and ends at the foot of p. 34; chapter V
begins on PDF 39.

## What was done

- Pass 1: read the four page images with the OCR text; manifest in `manifest.md`.
- Pass 2: every formula read from zooms (`zoom/`), the dense places at 600-800 dpi.
  Prose from the OCR, checked against the image. Formulas are tagged by hand
  (`\tag{214}` ...) as ch1-ch3 do, since the book numbers formulas 1-938 straight
  through; each has the `<!-- Original: formula N -->` comment and an id `ch4-eq-N`. The
  two unnumbered integrals have ids `ch4-eq-x4-plus-a4` and `ch4-eq-x4-minus-a4`.
- Pass 3: `./scan validate` clean; every reference has its target.

Displays counted per page: p. 31, 7; p. 32, 9 (221-227 and the two unnumbered displays in the
paragraph); p. 33, 4 (228-231; the fraction A/((x - a_k)^r sqrt(...)) is set inside the
line of text, so it is `<m>`); p. 34, 6 (232-235 and the two unnumbered integrals). The file
has 26 `md`.

No new macros (`\versin` already existed). No figures. No cross-references in the chapter.

## Looks wrong in the original (kept as printed)

- 224, PDF 36: the coefficient is printed 1/(bδ√2) (zoom p36e, 600 dpi: no exponent on δ),
  where 223 has 1/(bδ³√2). Kept.

## Faint or broken marks (kept at their sensible reading, with a comment)

- 214, PDF 35: the plus before a²/2 is broken (looks like "-:-"); read +.
- 223, PDF 36: a speck before dx in the numerator, not transcribed. The mark after the
  closing brace, before "where", is worn and looks like a period; read as a comma, as in 224.
- 224, PDF 36: the "1" of the second tan⁻¹ and the "= a" at the end are worn; read as
  printed elsewhere. No period at the end of 224.
- p. 32, PDF 36: the equation "p_0x^n + ... + p_n = 0," ends in a comma with a faint tail.

## Judgments for the reviewer

- Unnumbered integral of 1/(x^4 + a^4), PDF 38: a short dark stroke stands between "=" and
  the fraction 1/(4a³√2). On the 800-dpi zoom (p38i) it is the left end of the fraction bar,
  thicker than the rest, not a separate minus; read as no minus (which also gives the
  correct integral). Worth a look.
- δ in 223, 224 (PDF 36) is the upright δ glyph (small loop under a hooked stroke), not ∂.
- Multi-line formulas: the alignment follows the page (continuation lines begin with = or
  with a sign under the right-hand side); the integral of 228-235 stands alone on the first
  line, with the tag, as ch3 did with 109.
- `\left\{ ... \right.` / `\left. ... \right\}` split across rows in 223 and 224, so that the
  brace keeps its size; the original's braces span the line only.
- "multi-ple" (p. 34, at a line end) is joined as "multiple".
- The short rule before the two unnumbered integrals on p. 34 is not reproduced (no
  PreTeXt element); recorded in a comment.
- Chapter title case follows the placeholder and ch3 ("Miscellaneous algebraic
  expressions"); the page prints it in capitals.

## Renumbered divisions

None.

## Conventions to add

- Unnumbered formulas inside a chapter: an `md` with an id `chN-eq-<description>` and the
  comment `<!-- Original: unnumbered formula -->`. (Following ch3's practice, if it differs,
  the reviewer may align.)
- Root indices are written `\sqrt[n]{...}` (231, 232).
