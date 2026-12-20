---
id: UC-REV-12
title: Open the diff behind a change
status: active
version: 0.1.0
rev: 0
maturity: draft
area: REV
persona: [PER-DEV]
serves: [F-REV-1]
realizes: [F-REV-1.UC-4]
satisfies: [F-REV-1.AC2]
source: [SRC-2#UC-REV-12]
actors: [PER-ARC]
screens: [SCR-REV-03, SCR-REV-01]
hash: a6760c1a4853
pins: [definition@0.2.0]
---

G1: From any change-map node, file, requirement or issue, open its diff in one step: against the base, against the reviewed hash or since the last review.
P1: A review or an issue detail is open.
T1: The person clicks Open diff on a node (SCR-REV-01), or on an issue's commit or file chip (SCR-IMPL-02, SCR-TRC-01).
S1: The app resolves the range: the merge base with main, the work item's head, and, if a review exists, the reviewed hash.
S2: The diff viewer opens beside the map on the chosen file, scrolled to the node's symbol (SCR-REV-03).
S3: A range selector offers Since base, Since last review and Since reviewed hash; the viewer shows the chosen range and changed lines only by default.
S4: The person clicks Open in diff tool; the app starts the diff tool the person configured on the same range.
S5: Closing the viewer returns to the map at the same node (SCR-REV-01).
X1: S3 — there is no earlier review → Since last review is disabled with the reason.
X2: S1 — the reviewed hash is not reachable (the branch was rewritten) → a banner says so and the viewer shows the range against the merge base (PAT-9).
X3: S4 — no diff tool is configured → the button explains where to set one (SCR-SET-01).
X4: S2 — the file is binary or larger than the viewer's limit → the viewer shows the size and only the external tool is offered.
O1: Reading a diff writes nothing.
W1: `git diff <base>...<head> -- <path>`; `git diff <reviewed-hash> <head>`; `git difftool` with the same arguments.
