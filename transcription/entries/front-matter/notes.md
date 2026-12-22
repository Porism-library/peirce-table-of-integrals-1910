# Notes: front matter (PDF 5–6, printed pages [1]–[2])

## What was done
- Read both page images, OCR text checked against zooms of every block (title-page author and
  publisher blocks, copyright block, the italic note and signature, the imprint).
- Transcribed both pages into `source/entries/front-matter.ptx` (root `preface`, id
  `front-matter`, title kept), with page comments `page [1] (PDF 5)` and `page [2] (PDF 6)`.
- `./scan validate`: clean; every reference has its target.
- No displays, figures, tables, footnotes, cross-references or macros on these pages.
  No `xml:id`s added besides the root's.

## OCR errors corrected (the page is right)
- PDF 6: "COPYRIGUT, 1899, 1010" → Copyright, 1899, 1910; "RESERYED" → Reserved;
  "Srom wisprints" → from misprints; "Athenxzum" → Athenæum; "PIRO-/PRIETORS" → Proprietors.
- PDF 5: "HoLLIS" → Hollis.

## Judgments for the reviewer
- **Case (PDF 5, 6).** The title page and copyright block are set in capitals and small capitals;
  transcribed in ordinary case (scans.md: small capitals are typography). Signature
  "B. O. PEIRCE," likewise written "B. O. Peirce,".
- **Layout (PDF 5, 6).** Each centred block of the title page and verso is a `p` of its own;
  PreTeXt has no centring, and the lines are not run together into prose.
- **Italic (PDF 6).** The whole note and "Harvard University, Cambridge." are italic on the page;
  marked `<em>` to keep that visible. A reviewer may prefer them plain, as type style of a
  whole paragraph rather than emphasis.
- **Separators (PDF 5, 6).** The raised dots between city names and in the imprint are written
  as middle dots (·).
- **"522.2" (PDF 6)** under "All Rights Reserved": a printer's or catalogue number printed on the
  page; kept as a paragraph.
- **"PRO-/PRIETORS" (PDF 6)** is a line-end hyphen; joined as "Proprietors".
- **Imprint (PDF 6).** "The Athenæum Press" is in black letter with the æ ligature; kept æ,
  black letter not reproduced.
- **Not the book's (PDF 6).** Faint handwritten marks above the note and a stamp "GIFT" below
  the signature are a library's; not transcribed (comment in the source).
- The title page duplicates what PreTeXt's own title page prints from `main.ptx`
  (title, author); kept in the entry because the job asks for the whole printed entry.

## Unreadable
- Nothing.

## What looks wrong in the original
- Nothing.

## Renumbered divisions
- None.

## Conventions to add
- None needed (no mathematics). Possibly: "title-page blocks in ordinary case, one `p` each".
