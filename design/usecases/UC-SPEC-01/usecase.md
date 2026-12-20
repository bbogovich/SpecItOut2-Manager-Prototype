---
id: UC-SPEC-01
title: Pick up pushed requirements
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SPEC
persona: [PER-SM]
serves: [F-SPEC-1]
realizes: [F-SPEC-1.UC-1]
satisfies: [F-SPEC-1.AC1, F-SPEC-1.AC2, F-SPEC-1.AC3]
screens: [SCR-SPEC-02, SCR-SHELL-06]
source: [SRC-2#UC-SPEC-01]
hash: b5e37776099a
pins: [definition@0.2.0]
---

G1: See the requirements pushed from the definition arrive in a specification as a batch, stamped with their source version.
P1: A specification project is open and the person acts as Specification Maintainer of it.
P2: A definition change set was applied and its hand-off was written (UC-DEF-04 S5).
T1: The person opens the Specify view (⌘2) or the Inbox row "New batch for F-12 in CallSheet-Spec".
S1: The Incoming view lists batches, newest first: the work item each serves, how many requirements it holds, its definition version and its age (SCR-SPEC-02).
S2: The person selects a batch; the detail shows each pushed issue with its requirement title, the criteria it implements and the definition version it was stamped with.
S3: The lower list shows the other incoming issues of the specification: clarifications, corrections, proposed test cases and page-split proposals, each with type and source.
S4: The person chooses Take into drafting on a batch; the app starts the spec-author agent on it and the batch's state becomes Drafting (SCR-SESS-01).
X1: S1 — a batch belongs to a feature flagged for architect review → its row shows "held for architect" and Take into drafting is disabled until the architect has approved its requirements (UXQ-1).
X2: S1 — nothing is incoming → "No incoming requirements" and the last version of the specification.
X3: S4 — an agent is already drafting the batch → Take into drafting shows the running session instead.
O1: Nothing is written until S4; taking a batch starts the agent that opens a working branch for the issue.
K1: None.
W1: In the specification project: `sio issues list --type requirement --label triage`, `sio issues show N`; the batch is the issues stamped with the same definition version in their `--spec-ref`.
