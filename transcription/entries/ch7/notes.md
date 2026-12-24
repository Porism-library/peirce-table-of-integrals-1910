# Notes: ch7, VII. Elliptic integrals (printed pp. 66-72, PDF 70-76)

## What was done

- Pass 1: read the seven pages and their OCR (useless for the mathematics); manifest in
  `manifest.md`.
- Pass 2: transcribed the whole chapter into `source/entries/ch7.ptx`, mathematics from
  zooms (300-800 dpi, kept in `zoom/`), following ch6's form: one `p` per formula, a
  display with `\tag{N}` and `xml:id="ch7-eq-N"`, multi-line formulas as `mrow`s with the
  tag and id on the first line, page comments at each printed page.
- Pass 3: `./scan validate` is clean, every reference has its target.

Counts: 46 numbered formulas (524-569), all present; one footnote; the unnumbered
definitions at the head of p. 66, the two centred conditions (α > β > γ on p. 69,
α > β > γ > δ on p. 70) and the closing identity on p. 72 are unnumbered displays.
Displays per page were counted against the scan (p. 66: 10; p. 67: 7; p. 68: 8; p. 69: 8;
p. 70: 7; p. 71: 7; p. 72: 11).

## Renumbered divisions

None.

## Conventions to add

- **Elliptic function names**: am, sn, cn, dn, tn are roman; written
  `\operatorname{sn}` etc. in place. I did not add macros, since ch8 (§ C, Elliptic
  functions) may add the same names in parallel and a duplicate `\newcommand` would break
  the book. A reviewer may prefer book-wide macros `\sn`, `\cn`, `\dn`, `\am`, `\tn`.
- **Raised period after a large parenthesis**: the book sets the closing period of a
  formula ending in a tall parenthesis at mid-height (530, 531, 534-552 and others). Read
  as a period, not `\cdot` (comment at 530).

## Judgments for the reviewer

- **α, not a, in 542-557** (PDF 73-75). The letter in "α > β > γ" and in the integrands is
  the heavy, round, nearly upright α of the conventions, unlike the slim italic a of
  540-541 (zoom `p73e`, 800 dpi). 540, 541 use Latin a and b.
- **542 upper limit ∞** (PDF 73): the upper limit is small and worn; it is wider than the
  x of the lower limit and read as ∞ (zoom `p73d`). The mathematics (x > α, integrand in
  x − α) agrees.
- **524 condition punctuation** (PDF 70): "if k² < 1," — a comma, possibly a speck above
  it making it look like a semicolon (zoom `p70f`); read as the comma of 525.
- **548 final mark** (PDF 74): looks like a colon after the parenthesis; the upper dot is
  fainter, a speck; read as the period (zoom `p74b`).
- **Specks not transcribed**: left of the second line of 526 (PDF 71); after the
  denominator of 542 (PDF 73); above the minus in "α − β" in 551 (PDF 74); above the
  lines of 567-568 (PDF 76).
- **Footnote on 528**: the asterisk follows the formula number "528."; the footnote is
  attached to the formula's paragraph. "class-room" is hyphenated mid-line, kept.
- **The lines "where k² < 1, x = sin φ."** (p. 66) and **"where A₄ ≡ ..."** (p. 67) are set
  on lines of their own among displays, so they are display rows with `\text{where }`.
  "Since sin²θ ≡ ..., " on p. 72 is a line of prose with inline mathematics, followed by
  the display.
- **Condition lines set flush right** in 550-557 (on a line below the formula) are
  rendered as a third row indented with `\qquad`s.
- **569**: "dn ᵐ⁺⁴" is printed with a space before the exponent in the second line;
  written as `\operatorname{dn}^{m+4}` (typography only).

## What looks wrong in the original (kept as printed)

- 530 (PDF 71) and 534 (PDF 72): the condition reads "0 < x < 1", though the integral is
  real only for x > k' (resp. x > k'²). Confirmed on the zooms (`p71e`, `p72b`).

## Unreadable

Nothing.
