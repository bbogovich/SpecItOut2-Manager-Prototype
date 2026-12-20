---
id: UC-DEL-01
title: Check release readiness
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DEL
persona: [PER-PO]
actors: [release-scribe agent]
serves: [F-DEL-2]
realizes: [F-DEL-2.UC-1]
satisfies: [F-DEL-2.AC1]
screens: [SCR-DEF-07]
source: [SRC-2#UC-DEL-01]
hash: 810e88f94705
pins: [definition@0.2.0]
---

G1: See what is accepted, what blocks and whether every review is approved or waived.
P1: An implementation project has at least one accepted work item since the last release.
T1: The person opens the Release view (⌘3) of SpecItOut.
S1: The readiness panel shows the candidate's version, the work items included and, for each, a checkmark, a warning or a blocker (SCR-DEF-07).
S2: The checks run `sio release check` and list: unaccepted items, open bugs at or above a severity, unapproved or unwaived reviews, suspects and drafts left, and a failing build of the documentation.
S3: The person selects a blocker; the inspector shows its cause with an ID chip that opens the item.
S4: The person changes the severity threshold; the panel recomputes.
X1: S2 — the check fails to run → a banner shows the command and Retry.
X2: S1 — a repository of the product is not in the workspace → a warning names it; readiness cannot be called complete.
O1: Nothing is written.
K1: None.
W1: `sio release check --since v1.2.0 --severity high` in the implementation project.
