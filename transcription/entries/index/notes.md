# Notes: Page index (entry `index`, printed p. 152, PDF 156)

## What was done
- Read the page image, then zoomed every line at 300 dpi (zooms a1, a2, a3, b1, b2) and the damaged word at 600 dpi (zoom hyp). The prose comes from the OCR, checked against the zooms. The mathematics was read from the zooms.
- I transcribed the page into `source/entries/index.ptx`. It has two titled `paragraphs` (`index-integrals`, `index-auxiliary`), and each holds a two-column `tabular`: subject on the left, pages on the right. The root id `book-index` from the placeholder is kept.
- `./scan validate`: clean, and every reference has its target.
- One display-math count: the page has no displays; all mathematics is inline in the table cells.

## Judgments for the reviewer (all PDF 156)
1. **Layout.** The page is a list with leader dots. It is set as a tabular, and the leader dots are left out as typography. The column head "Pages" (small capitals) is a header row of the first tabular.
2. **Ditto marks.** Under "Rational algebraic expressions involving" and "Irrational algebraic expressions involving", the page prints four ditto marks, one under each word. They are shaped like opening double quotes. I wrote them as four `<lq/>`, kept as ditto marks rather than spelled out as the words.
3. **Page numbers as links** (rule 4). Each page number or range is an `xref text="custom"` with the printed numbers as its text. It points to the division where the subject begins, or to the first formula of the subject when that subject starts partway through a chapter:
   - 11–13 → `ch2-eq-83` (the first formula with both (a'+b'x) and X)
   - 31 → `ch4-eq-214`
   - 32–34 → `ch4-eq-221` (the first formula on p. 32)
   - 35–37 → `ch5`
   - 38–51 → `ch5-eq-260`
   - 51–53 → `ch5-eq-380`
   - 53–56 → `ch5-eq-401`
   - 56–58 → `ch5-eq-426`
   - 58–61 → `ch5-eq-446`
   - 84–87 → `ch8-section-c`. This range also covers section D, Bessel's Functions.
   - 110–114 → `ch8-section-i`. This range also covers section J.
   - All other links go to the chapter or lettered section of the same name: `ch1`, `ch2-section-a` to `-d`, `ch3-section-a` to `-e`, `ch6`, `ch7`, `ch8-section-a`, `-b`, `-e`, `-f`, `-g`, `-h`.
4. **Pages 115–151** are in the entry `tables`, which is still a placeholder with no ids inside it. Those numbers are written as printed, each followed by `<!-- XREF: page N (PDF M), ... -->`. Once `tables` is transcribed, they can become xrefs.
5. **Mathematics as printed:**
   - "√(2 ax − x²)" is printed with a thin space; it is written `\sqrt{2ax - x^2}`.
   - The n of ⁿ√(a + bx) sits over the radical sign: `\sqrt[n]{a + bx}`.
   - Γ(x) is printed with a space, "Γ (x)"; it is written `\Gamma(x)`.

## Looks wrong in the original (kept as printed)
- The line for √(2ax − x²), page 31, is out of page order. It is printed between the 20–23 and 23–27 lines, and is kept there, with a comment.

## Faint or damaged marks
- "Table of hyperbolic functions": the final s is a damaged glyph that looks like "з" (zoom hyp). It is read as s, with a comment.
- In the √(x² ± a²) row, the second ditto mark is worn to two dots. It is read as a ditto.

## Conventions to add
- Ditto marks in a list or table are written `<lq/>`, one per word they stand for. The book prints them as opening double quotes.
- In this index, page references are xrefs to the first element of the subject, as listed above.

## Renumbered divisions
None. The two parts are unnumbered `paragraphs`.
