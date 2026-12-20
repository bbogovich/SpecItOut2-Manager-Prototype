---
id: UC-DOC-02
title: Annotate a passage
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DOC
persona: [all]
serves: [F-DOC-2]
realizes: [F-DOC-2.UC-1]
satisfies: [F-DOC-2.AC1, F-DOC-2.AC2, F-DOC-2.AC3]
screens: [SCR-DOC-01, DLG-DOC-01, SCR-DOC-02]
source: [SRC-10#annotations, SRC-8#annotations]
hash: 25456f8de548
pins: [definition@0.2.0]
---

G1: Mark the passage I want to comment on and say what I think, precisely enough that it can be found again.
P1: A page is open in the viewer.
T1: The person turns on Annotate (⇧⌘A) in the viewer's toolbar.
S1: Blocks of the page outline on hover (SCR-DOC-01).
S2: The person clicks a block to mark it whole, or selects text inside a block; a small Annotate button appears at the selection.
S3: The composer opens, showing the quote, the kind (comment, clarification, change request, page note, prompt), the target project and a body field (DLG-DOC-01).
S4: The person writes the body and clicks Save; the mark is drawn on the page with an amber bar and listed in the side list (SCR-DOC-02).
X1: S2 — the passage is a diagram or an image → the block is marked and the quote says "diagram on line 42"; text selection is not offered.
X2: S2 — the passage is generated (a table of items, a navigation entry) → "This part is generated from <ID>"; the mark is made on the item's own source block.
X3: S4 — the person cancels → no mark is made.
O1: The mark is stored locally (outside the repository) with quote, prefix, suffix, source file, source line, block hash and site version (ST-8: draft). Nothing is sent anywhere.
K1: None.
W1: `sio notes add --page <page> --anchor-json '{"page":…,"heading-path":[…],"block":"…","quote":"…","spec-version":"0.3.1"}' --body "…"` files it directly; an unfiled mark has no equivalent.
