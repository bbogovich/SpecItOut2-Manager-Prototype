---
id: UC-REV-01
title: Review a work item's change map
status: active
version: 0.1.0
rev: 0
maturity: draft
area: REV
persona: [PER-DEV]
serves: [F-REV-1]
realizes: [F-REV-1.UC-1]
satisfies: [F-REV-1.AC1, F-REV-1.AC2]
source: [SRC-2#UC-REV-01]
actors: [review-packer agent, challenger agent]
screens: [SCR-REV-01, SCR-REV-02, SCR-REV-03]
hash: c26f0470e106
pins: [definition@0.2.0]
---

G1: Read the changes of a work item once, grouped by requirement, file and symbol, with changes that trace to no requirement shown apart.
P1: Every implementation issue of the work item is at in-review, and the review-packer agent has written the review pack.
T1: The person opens Review (⌘3) and selects the work item, or opens the 'Review work item F-12' row of the inbox (SCR-SHELL-06).
S1: Review lists work items that have issues at in-review, each with its issue count, requirements and age (SCR-REV-01).
S2: The person selects a work item; the change map shows one group per requirement with its title, its acceptance criteria, the issues that implemented it, and the tests that cover it (SCR-REV-01).
S3: Under each requirement the changes are listed by file and by symbol with counts of added and removed lines.
S4: Changes that trace to no requirement are listed apart under 'Changes with no requirement', each with the reason the agent gave (build file, refactor, unknown).
S5: The header shows the checks that ran: tests, documents check and the challenger's findings.
S6: For any node the person clicks Open diff (UC-REV-12), asks about it (UC-REV-03), or marks it read; the progress count of read nodes updates.
S7: When every node is read and no correction is open, Approve review… is enabled (UC-REV-06).
X1: S2 — no pack exists → 'No review pack' with Run review-packer, which opens the start sheet (DLG-SESS-01).
X2: S2 — the work item's branch moved since the pack was written → a banner says so with Refresh pack; the read marks are kept for nodes whose diff did not change (PAT-9).
X3: S4 — the person disagrees that a change is untraced → Request correction… files a specification or code correction (DLG-REV-01).
X4: S1 — a work item has issues at in-review and others still in-progress → it is listed as 'not ready' and Approve review… stays disabled.
O1: Read marks are kept locally; nothing is written to the project until the person decides (UC-REV-06, UC-REV-04).
W1: The sdd-review skill in an agent session: the review-packer agent writes the pack; `sio issues list --label in-review`; `git diff` per file.
W2: The plugins have no `sio review map` command (UXQ-1); the map is read from the pack the review-packer agent writes.
