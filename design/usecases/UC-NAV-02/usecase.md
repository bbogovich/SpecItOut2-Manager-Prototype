---
id: UC-NAV-02
title: Work the inbox of decisions awaiting me
status: active
version: 0.1.0
rev: 0
maturity: draft
area: NAV
persona: [all]
serves: [F-NAV-1]
realizes: [F-NAV-1.UC-1]
satisfies: [F-NAV-1.AC1, F-NAV-1.AC2, F-NAV-1.AC3, F-NAV-1.AC4]
screens: [SCR-SHELL-06, SCR-SHELL-04, DLG-GATE-01]
flow: FL-NAV-02
source: [SRC-2#UC-NAV-02, SRC-2#UXD-23]
hash: 7b33ca3485f9
pins: [definition@0.2.0]
---

G1: See every decision waiting on the acting role, with its evidence, and decide it in as few steps as possible.
P1: A workspace is open and the person holds at least one role in one of its projects.
T1: The person opens any app (the Inbox is the home view, APP-6), or chooses Inbox in the sidebar (⇧⌘I).
S1: The Inbox lists the waiting decisions grouped by project, oldest waiting first, each with its kind, ID chip, title, age and owning app (SCR-SHELL-06).
S2: The person selects a row; the inspector shows the evidence: the item, its diff or report, the checks that ran and what deciding it changes (SCR-SHELL-04).
S3: For a decision this app owns, the person chooses Decide… (⌘↩) and the gate sheet opens (DLG-GATE-01, UC-GATE-01).
S4: For a decision another app owns, the person chooses "Open in BuildItOut" (or the owning app's name); that app opens on the item (UC-NAV-11).
S5: For a question an agent parked, the person chooses Answer…; the agent's session opens in the dock with the question in view (SCR-SESS-01).
S6: After the decision the row leaves the list and the next row is selected.
X1: S1 — nothing waits → "Nothing waits on you as Developer" and the agents now working, with the next scheduled gates.
X2: S4 — the owning app is not installed → the item opens read-only here with the terminal command that does the work (UC-NAV-11).
X3: S2 — the evidence is missing (for example the review report was not generated) → the row is marked "Evidence missing" and Decide… is not offered; the inspector says what to run.
X4: S3 — the item changed since it was listed → the sheet shows "Changed meanwhile" and asks the person to review again before deciding (PAT-9).
X5: S1 — a project's list cannot be read → that project's group shows a banner naming the failed command with Retry and Show log (DLG-CMN-04); other groups stay usable.
O1: Each decision is recorded on the item with the person and the role; the row leaves the inbox of every app.
K1: The gate belongs to the item's stage; agents never decide (UXR-GEN-003).
W1: `sio issues list --label ready` or `vio issues list --label ready` per project, then the stage's skill in an agent session; a person approves with `--actor human:<alias>`.
