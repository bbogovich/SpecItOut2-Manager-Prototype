---
id: UC-SPEC-02
title: Refine drafted requirements
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SPEC
persona: [PER-SM]
actors: [spec-author agent; spec-reviewer agent]
serves: [F-SPEC-2]
realizes: [F-SPEC-2.UC-1]
satisfies: [F-SPEC-2.AC1, F-SPEC-2.AC2, F-SPEC-2.AC3, F-SPEC-2.AC4]
screens: [SCR-SPEC-03, SCR-DOC-03, SCR-SESS-01]
flow: FL-SPEC-01
source: [SRC-2#UC-SPEC-02, SRC-2#UXD-19]
hash: 54bc0e17bfd5
pins: [definition@0.2.0]
---

G1: Make clauses, prose and test cases precise and consistent with the rest of the specification, and see each change against the base.
P1: A batch is in drafting; its issues carry drafts on a working branch of the specification.
T1: The person opens the Inbox row "Refine drafts for F-12" or the batch's Open change set (SCR-SPEC-03).
S1: The change-set review lists each drafted item with its kind (new, revision, correction) and a state: drafted, reviewed, ready (SCR-SPEC-03).
S2: The person selects an item; the main pane shows the base text and the draft, with changed clauses marked, then its prose and its test cases with their diffs (SCR-DOC-03).
S3: The person edits a clause directly in the draft; the edit is a change to the working branch with the person as author.
S4: Or the person writes a comment and sends it to the spec-author agent; the issue is labelled feedback-provided and the agent revises in its session (SCR-SESS-01).
S5: The app runs the checker for the change set (`sio change validate`) and shows its findings under the item; each finding names a clause.
S6: When the spec-reviewer has passed an item and the checker is clean the person marks it Ready; the issue is labelled ready and the item counts toward the architect's decision.
X1: S5 — the check fails → Mark ready is disabled for the item and says which finding blocks.
X2: S3 — the base moved since the draft was begun (an apply merged) → the item shows "Base changed" with Compare three ways and Rebase draft.
X3: S2 — a draft touches an item that is generated or approved outside a draft → editing is refused; the item must be added to the change set first (`sio change start … ID`).
O1: Edits are commits to the change branch by `human:<alias>`; comments and revisions are attributed to agents by name; approved text is unchanged.
K1: Marking ready is a proposal, not a gate; the gate is UC-SPEC-04.
W1: `sio change start N R-CAL-004 --new R-CAL-009=requirements:calendar:time:"Call time" `, the skill sdd-specify (or sdd-revise for a revision), `sio change record N --kind revision --summary "…"`, `sio change validate N`, `sio issues label N --set ready`.
