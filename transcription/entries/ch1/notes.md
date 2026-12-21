# Notes: ch1, I. Fundamental forms (printed pp. 3-4, PDF 7-8)

## What was done
- Read the OCR (`./scan pagetext 7 8`) and the page images. The supplied close-ups
  (`closeups/007-1.png`, `008-1.png`) are only a narrow strip at the left margin, so all
  mathematics was read from `./scan zoom` at 300 dpi (p7a, p7b, p8a, p8b, p8c) and the doubtful
  places at 600 dpi (a1, a2, a6, b3, c8, d20), all in `transcription/entries/ch1/zoom/`.
- Wrote `source/entries/ch1.ptx`: formulas 1-20 (with 19 a, 19 b) as 21 displays, one prose
  paragraph. Display count matches the page: p. 3 has 10, p. 4 has 11.
- Added macros `\ctn`, `\versin`, `\coversin` (`\operatorname{...}`) to `source/main.ptx`.
- `./scan validate`: clean, every reference has its target.

## Glyph checks (glyph reference)
- a / α, PDF 7: settled on zooms a1 (formula 1, `a dx = ax`), a2 (formula 2) and a6
  (formula 6, `a^x log a dx = a^x`): every one is the slim slanted italic a, as in the reference's
  "b > a". No α on these pages.
- w / ω, PDF 8: the w in formula 18 and in "u, v, w, and y" is the slanted Latin w (zoom p8b),
  as the text says (functions u, v, w, y).
- No relation signs other than `=` on either page; no < or >.
- PDF 8 has no a at all in mathematics.

## Not settled / for the reviewer
- **Formula numbering (PDF 7-8).** The book numbers its formulas 1-938 through the whole volume,
  and cites them by bare number ("[See 247.]"). I kept the printed numbers with hand labels
  `\tag{1}` ... `\tag{20}`, `\tag{19a}`, `\tag{19b}` instead of `number="yes"`, because
  PreTeXt's chapter-prefixed numbering would print formula 1 as 1.1 and, in later chapters,
  formula 21 as 2.1, so no number in the book would match the scan or its own cross-references,
  and 19 a / 19 b need hand labels anyway. The standing rule for books says chapter-prefixed
  numbering; please confirm or reverse this for the whole book (see "Conventions to add").
- **General heading "TABLE OF INTEGRALS." (PDF 7, top).** Printed above "I. FUNDAMENTAL FORMS."
  as a heading over all the chapters. It is not this chapter's heading, so it is left out of
  the entry (a comment marks the place). The book's structure may want it somewhere (for
  instance as a part or a front-matter remark); that is a book-level decision.
- **Title** is written "Fundamental forms" (the placeholder's form); the scan prints it in
  capitals, "I. FUNDAMENTAL FORMS.", which is typography.

## Faint or broken marks (kept at their sensible reading, with a comment)
- Formula 8, PDF 7 (zoom c8): the last x of "cos⁻¹x" is worn and looks like χ; read as x.
- Formula 20, PDF 8 (zoom d20): the y of the inner "dy" in the denominator is broken (looks like
  a dotless ı with a tail); read as dy, which the formula requires.

## Looks wrong in the original (kept as printed)
- Formula 8 (PDF 7) and formula 20 (PDF 8) end with no period; every other formula on these
  pages ends with one. Confirmed on zooms c8 and d20.

## Other reading decisions
- Formula 3 (PDF 7, zoom b3): the bracketed remark "[log x = log(−x) + (2k+1)πi.]" is printed on
  the formula's line, so it is part of the same display, after a `\quad`. The closing bracket is
  slightly worn at the top; it is an ordinary ].
- Words inside formulas ("or", "when m is different from", "etc.") are `\text{}`.
- Inverse functions are written as printed, `\tan^{-1}x`, `\ctn^{-1}x`, `\versin^{-1}x` etc.
- `\,` before each dx/du/dv (spacing only).

## Renumbered divisions
None.

## Conventions to add
- **Formula numbers:** printed formula number as a hand label `\tag{N}` on the display, with
  `xml:id` `chK-eq-N` (`chK-eq-19a` for lettered ones); a cross-reference "[See 247.]" would then be
  `<xref ref="..." text="custom">247</xref>`. (Proposed; see above.)
- **Function names:** `\ctn`, `\versin`, `\coversin` macros (in `main.ptx`) for ctn, versin,
  coversin; `\sin^{-1}x` style for inverse functions.
