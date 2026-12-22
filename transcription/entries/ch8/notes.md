# Notes: chapter VIII, Auxiliary formulas (ch8)

PDF pages 77-118, printed pages 73-114. Written to `source/entries/ch8.ptx`; six macros added
to `source/main.ptx`. `./scan validate`: clean, every reference has its target.

## What was done

- Pass 1: read every page image with the OCR text beside it; manifest in `manifest.md`.
- Pass 2: transcribed page by page. Prose from the OCR checked against the page; every formula
  read from 300-dpi zooms (600 dpi where a sign or letter was in doubt); zooms are in `zoom/`
  under names `pNNx` (NN = PDF page). A page comment `<!-- page N (PDF M) -->` marks each printed
  page; for the long displays 807, 866 and the spherical-coördinates list, the comment is inside
  the `md`, between `mrow`s.
- Formulas 570-938 are hand-tagged displays (`\tag{N}`, id `ch8-eq-N`), as in chapters I-VII.
  Multi-line formulas are aligned `mrow`s with the tag on the first row.
- The constants on p. 109 were checked against computed values: all twelve agree.
- Pass 3: `./scan validate` clean.

## Renumbered divisions

The lettered parts A-J become sections (PreTeXt numbers them 8.1-8.10):

| printed | PreTeXt | xml:id |
|---|---|---|
| A. Trigonometric Functions | 8.1 | ch8-section-a |
| B. Hyperbolic Functions | 8.2 | ch8-section-b |
| C. Elliptic Functions | 8.3 | ch8-section-c |
| D. Bessel's Functions | 8.4 | ch8-section-d |
| E. Series and Products | 8.5 | ch8-section-e |
| F. Derivatives | 8.6 | ch8-section-f |
| G. Miscellaneous Formulas | 8.7 | ch8-section-g |
| H. Certain Constants | 8.8 | ch8-section-h |
| I. General Formulas of Integration | 8.9 | ch8-section-i |
| J (printed without its period) Integrals Useful in the Theory of Alternating Currents | 8.10 | ch8-section-j |

No reference to any of them appears in this entry.

## References

- In the entry: p. 87, [When n is an integer 819 may be used.] is an `xref` to `ch8-eq-819`;
  p. 109, "Equations 893 to 897" are `xref`s to `ch8-eq-893` and `ch8-eq-897` (printed "397").
- From other entries: ch5 (formula 239) cites "[See 651.]" with an XREF comment; its target is now
  `ch8-eq-651`, so that reference can become an `xref`. (I could not edit ch5.)

## Unreadable / supplied

- PDF 89 (p. 85): the number of formula 721 has not printed (only specks remain). 721 is supplied
  from the sequence 720, 722; `UNREADABLE` comment kept.

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 87 (p. 83): the formula between 698 and 700 is numbered **799** (zoom p87b). Kept as
  `\tag{799}`; id `ch8-eq-699`. The real 799 is on p. 94.
- PDF 113 (p. 109): the formula after 896 is numbered **397** (zoom p113d, 600 dpi, a clean 3);
  the text above calls it 897. Kept as `\tag{397}`; id `ch8-eq-897`.
- PDF 99 (p. 95), 807: the term k³ ∂f(x, y)/∂y³ has no exponent on the upper ∂ (zoom p99a).
- PDF 104 (p. 100), 863: ∂²f/∂²v (not ∂v²) in the third term (zoom p104b).
- PDF 104 (p. 100), 864: in D_x²z the middle term has D_xD_yf, where D_xD_zf is expected
  (zoom p104d, 600 dpi).
- PDF 106 (p. 102): "u ≡ r² ≡ x² + y² + z²" (where u ≡ r is expected; zoom p106c).
- PDF 108 (p. 104), 871: the third fraction stands alone on its line with no "=" before it
  (zoom p108d, 600 dpi).
- PDF 110 (p. 106), 878: the last line ends "D_y²v" where u is expected (zoom p110d, 600 dpi).
  The letter is the book's italic v, which on this page looks like r; it is not u.
- PDF 115 (p. 111), 919: the numerator is F' alone, without dx.
- PDF 116 (p. 112), 929: the second numerator is sin(ωt + λ)·cos(ωt + λ) (μ expected).
- PDF 92 (p. 88)/PDF 94 (p. 90): "(−1)ⁿ = 0." ends the first Bernoulli relation; 764's bracket is
  [x < 2π.] (not x²). Kept as printed.
- PDF 101 (p. 97), 825: (du²/dx²) as printed.
- PDF 85 (p. 81), 662: the denominator has ±, as printed.
- PDF 89 (p. 85), 713: the second fraction is k²(cn u + dn u)/k²(1 + cn u), both k without prime,
  as printed.
- Final periods missing on the page (kept so): 650, 672, 682, 830, 897 (printed 397), 927, 929.

## Faint or broken marks read at their sensible value (commented in the source)

- PDF 82: period after the last C of 633's line "2S = A + B + C" faint.
- PDF 83: 643, exponent of the last x in the first line broken (read 2); exponent ½ after the
  bracket in the second line faint.
- PDF 85: 665, a speck above the final stop (read as a period).
- PDF 86: 683, minus sign of sech⁻¹ broken.
- PDF 101: 822 and 828, the first d broken (looks like l, or a dot).
- PDF 104: 864, exponents of the last (D_z f) in both fractions broken (read 3).
- PDF 114: 900, the closing parenthesis broken.
- PDF 115: 923, ω of the denominator broken.

## Judgments for the reviewer

1. **PDF 87 (p. 83), formula 704.** After "u = log tan(¼π + ½ gd u)." the line carries
   "∫ sec x dx = gd⁻¹x." in lighter ink and another face (italic *gd*, where the book prints gd
   roman). It may be an addition to this copy rather than the book's. Transcribed, with a comment;
   please decide whether it stays.
2. **Reader's marks.** PDF 85 (p. 81): red-ink handwriting beside 655 and 656
   ("cos ix = cosh x", "⇒ sin ix = i sinh x"): not transcribed. PDF 93 (p. 89): a pencil tick in the
   margin by 760: not transcribed.
3. **α / a.** The trigonometric formulas on pp. 73-80 (570-616) use α and β (heavy, round, upright,
   as in conventions; the table 574 prints the classic α). The plane and spherical triangle
   formulas (617-642) use italic a, b, c. Formula 610 has italic a (a^{x+yi}). Formulas 935-938 use
   α (e^{αt}, α² + ω²), checked at 600 dpi (zoom p117f).
4. **∂ in the bracket after 933** (PDF 117): transcribed `\partial` as the conventions require;
   934 uses δ.
5. **Numbered paragraphs** 739, 859, 882, 891: the number is written as text ("739.") at the start
   of the paragraph, which carries the id, since PreTeXt cannot tag a paragraph. Likewise the
   tables 574 and 575: a paragraph "574." carries the id, then a bare `tabular`.
6. **Stokes's Theorem** (PDF 112): set as a `theorem` titled "Stokes's Theorem" (run-in head in the
   original); PreTeXt adds "Theorem 8.1".
7. **Σ** in 792-795 is printed as a capital sigma in the line, not a large operator: `\Sigma`.
8. **"Δn u"** (p. 84) written `\operatorname{\Delta n} u`.
9. **Brackets of convergence** ("[x² < 1.]") set flush right on the page are kept at the end of
   the display's last row, after `\qquad`.
10. **Short rules** between groups of formulas are not reproduced; a comment marks each.
11. **Hyphenation**: "semi-convergent" (line end, p. 87) as "semiconvergent" (survey's spelling);
    "anti-trigonometric" (mid-line, p. 79) kept hyphenated; "coördi-nate" (line end, p. 107) as
    "coördinate"; "curvi-linear" (p. 109) as "curvilinear".

## Conventions to add

- Elliptic-function and Gudermannian operators: `\am`, `\sn`, `\cn`, `\dn`, `\tn`, `\gd` (now in
  `docinfo/macros`); "Δn u" as `\operatorname{\Delta n} u`.
- A printed formula number that is out of sequence (799 for 699, 397 for 897) is kept in `\tag{}`,
  and the `xml:id` uses the number the sequence requires.
- A numbered paragraph or numbered table: the number as text at the start of a paragraph carrying
  the `xml:id`.
- In-line capital sigma used as a summation sign: `\Sigma`.
