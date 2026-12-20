---
id: UC-DOC-03
title: File annotations as an issue or note
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DOC
persona: [PER-PO, PER-SM, PER-DEV, PER-UX]
serves: [F-DOC-3]
realizes: [F-DOC-3.UC-1]
satisfies: [F-DOC-3.AC1, F-DOC-3.AC2, F-DOC-3.AC3]
screens: [SCR-DOC-02, DLG-DOC-01, SCR-DOC-01, DLG-CMN-04]
flow: FL-DOC-01
source: [SRC-2#UXD-6, SRC-2#PAT-6]
hash: 531e4a12185f
pins: [definition@0.2.0]
---

G1: Send my marks where they belong: an issue, a clarification question, a page note or an agent prompt.
P1: At least one mark exists, in draft.
T1: The person selects marks in the side list and clicks File… (⌘↩), or changes a mark's kind in the composer and clicks File.
S1: The side list shows marks grouped by page and kind, with checkboxes (SCR-DOC-02).
S2: The person selects one or more marks; the composer for several shows the combined quotes, one title and one body (DLG-DOC-01).
S3: The person chooses what to make: Change request or Correction (an issue), Clarification (a `needs-clarification` question on the nearest issue or a new one), Page note, or Prompt for an agent.
S4: The person chooses the target project (defaults to the tier's project) and clicks File.
S5: The app runs the project's issue client with the anchor; the mark turns from draft to filed and shows the new ID chip (#58 or note n-3).
S6: The page shows the filed mark with its chip; clicking the chip opens the item.
X1: S4 — a page note is chosen → the note is attached to the page and appears for the next reader; it cannot be edited (notes are write-once).
X2: S5 — the issue client fails (offline, locked) → the sheet stays open with the exact error and Retry; the marks stay in draft (DLG-CMN-04).
X3: S3 — Prompt for an agent → the marks and their instruction go to the Start agent sheet as the prompt (UC-SESS-01).
X4: S4 — the target project is a definition tier → the issue is typed as a change request that follows the tier's labels (`triage`); a specification tier gets a correction.
O1: Each filed mark records its issue or note ID; the issue carries `--anchor-json` with page, heading path, block, quote and site version, so the issue shows the passage.
K1: Filing is a proposal. The issue still goes through the tier's own gates.
W1: `sio issues create --type change-request --title "…" --body-file b.md --anchor-json '{…}'`; `sio notes add --page <page> --anchor-json '{…}' --body "…"`; `sio issues create --type clarification …`.
