---
id: UC-SPEC-04
title: Approve a specification change set
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SPEC
persona: [PER-ARC]
actors: [spec-reviewer agent; sdd-apply agent session]
serves: [F-SPEC-4]
realizes: [F-SPEC-4.UC-1]
satisfies: [F-SPEC-4.AC1, F-SPEC-4.AC2, F-SPEC-4.AC3]
screens: [SCR-SPEC-03, DLG-GATE-01, SCR-ARC-04]
flow: FL-SPEC-01
source: [SRC-2#UC-SPEC-04, SRC-2#UXD-33]
hash: 042e5dfb23c1
pins: [definition@0.2.0]
---

G1: Approve the drafts of a change set as one decision; change records are written and the specification version moves.
P1: Every item of the change set is Ready, the checker is clean and the spec-reviewer has passed it.
P2: The person acts as Architect of the specification; where the feature is flagged for architect review, the review has been approved in ArchItOut.
T1: The person opens the Inbox row "Approve change set for F-12" or presses Approve change set… in the change-set review (⌘↩).
S1: The gate sheet opens (DLG-GATE-01) listing every ready draft as a line with its kind, its diff summary and its test cases, and the checker's result.
S2: The sheet states the consequences: the new specification version, the items that become suspect, and the targets whose implementation will be told.
S3: The person chooses Approve; the app labels each issue of the change set approved (`--actor human:<alias>`), one decision recorded per issue.
S4: The app queues an apply entry for each issue and starts the apply: an agent runs sdd-apply, which writes the change records, raises the version, rebuilds the site, merges the working branch and closes the issue (SCR-SESS-01).
S5: The change-set review shows the new version and each item as applied; the Inbox rows leave.
S6: The person declares the specification ready for implementation in the architect's application (SCR-ARC-04); this app shows the declaration, it does not make it.
X1: S1 — a draft is not Ready or fails the check → it is listed as excluded with the reason; the person approves the rest or returns.
X2: S3 — the person chooses Request changes with a reason on one item → that issue is labelled feedback-provided and the others stay ready.
X3: S3 — the person chooses Reject → the issue is closed as not planned with the reason; the working branch is kept for reference.
X4: S4 — apply fails (merge conflict, check) → the issue stays approved, the agent's tab shows the failure, and the Inbox shows "Apply failed" (PAT-5).
O1: Each issue is labelled approved by `human:<alias>` with the acting role; the specification version is raised; a change record exists per item.
K1: The Specify gate. Only the Architect decides it; evidence: the drafts against their base, the reviewer's pass, the clean check. An agent never approves.
W1: `sio change validate N`, `sio issues label N --set approved --actor human:ben`, then `sio issues enqueue --action apply N` with the skill sdd-apply (or `sio change apply N --bump minor --summary "…"`).
