---
id: UC-DEL-08
title: Run an acceptance item
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DEL
persona: [PER-PO]
actors: [PER-DEV (builds and runs)]
serves: [F-DEL-1]
realizes: [F-DEL-1.UC-1]
satisfies: [F-DEL-1.AC1, F-DEL-1.AC2, F-DEL-1.AC4]
screens: [SCR-DEL-01, SCR-TEST-02, DLG-CMN-02]
source: [SRC-2#UC-TEST-04]
hash: 9f236c396d3f
pins: [definition@0.2.0]
---

G1: Try the feature against its acceptance criteria and record the result of each acceptance item.
P1: The work item's implementation changes are verified and its acceptance items exist (the planner filed them from the criteria).
P2: The person acts as Product Owner.
T1: The person opens the Inbox row "Try F-12: 5 acceptance items" or Accept in the card's context menu.
S1: The acceptance list shows the work item's items with their criterion, steps, expected result and state: open, passed, failed or waived (SCR-DEL-01).
S2: The person selects an item; the right pane shows its steps and expected result and the criterion it comes from.
S3: Where the build must be tried, the person chooses Open build and run; BuildItOut opens on the item's run view (SCR-TEST-02), with the steps beside the running build (APP-7, UXQ-3).
S4: The person follows the steps, then chooses Pass, Fail or Waive. Pass records the result; Fail asks what was observed and files a bug linked to the item; Waive asks for a reason.
S5: The list updates the item's state and the work item's count, for example "3 of 5 passed".
X1: S3 — BuildItOut is not installed → the steps are shown with the terminal commands that build and run the product; the person records the result here.
X2: S4 — the person chooses Fail → the sheet asks for the observed result and offers to attach a note or screenshot; the bug is filed at triage citing the criterion and the work item (UC-COR bug path).
X3: S4 — the person chooses Waive → a reason is required and the item shows it wherever the work item is shown.
O1: Each result is recorded with `human:<alias>`, the acting role and what was observed; a failed item has a linked bug.
K1: None; acceptance is decided in UC-DEL-09.
W1: `sio items status --work-item F-12`, `sio items result ITEM --outcome pass --observed "…"`, `sio items result ITEM --outcome fail --observed "…" --bug`, `sio items result ITEM --outcome skip --observed "reason"` for a waiver.
