---
id: UC-GATE-01
title: Decide a gate
status: active
version: 0.1.0
rev: 0
maturity: draft
area: GATE
persona: [all]
serves: [F-GEN-1]
realizes: [F-GEN-1.UC-1]
satisfies: [F-GEN-1.AC1, F-GEN-1.AC5, F-NAV-1.AC2]
screens: [DLG-GATE-01, SCR-SHELL-04]
source: [SRC-2#DLG-GATE-01, SRC-2#UXR-GEN-005]
hash: 06f8654bf2fe
pins: [definition@0.2.0]
---

G1: Approve, send back or reject one item with its evidence in front of me, knowing what the decision changes, and have it recorded as mine.
P1: An item waits at a gate that belongs to the acting role (PAT-1); the evidence exists; the app opening the sheet owns the gate.
T1: The person chooses Decide… (⌘↩) on an inbox row, on an item, or in the owning view.
S1: The gate sheet opens with the item, the gate's name and the acting role (DLG-GATE-01).
S2: The evidence is shown first: the item's text or diff against the approved base, the report or checks, and the author (an agent or a person).
S3: The consequences are listed: what becomes approved, which suspects will be raised, which queue entries or downstream issues change.
S4: The person chooses Approve, Request changes (a comment is required) or Reject (a reason is required) (⌘↩, ⌥⌘↩, ⌘⌫).
S5: The sheet records the decision, closes, and shows the result in a banner naming what happened; when more gates are chained, it continues with the next step (UC-NAV-08).
X1: S2 — evidence missing → Approve is not offered; the sheet says what is missing and how to produce it.
X2: S2 — the item's hash differs from the evidence the person was shown (changed meanwhile) → the sheet reloads the evidence and the person decides again (PAT-9).
X3: S4 — the person holds no role for this gate → the sheet opens read-only with the evidence and names the role that decides.
X4: S5 — recording fails (the command, a signature or a conflict) → the decision is not made; the sheet names the failed command with Retry and Show log (DLG-CMN-04).
O1: The decision is written to the item with the person's alias, the acting role, the time and the evidence hash (`--actor human:<alias>`); an approval is bound to that hash; the row leaves every app's inbox.
K1: The decision belongs to the gate of the item's stage; an agent's command can never set approved (UXR-GEN-003); decisions are not undone, only reversed by a new decision (UXR-GEN-006).
W1: `sio issues label <n> --set approved --actor human:<alias>` (request changes: `sio issues comment <n> …` then `sio issues label <n> --set feedback-provided`; reject: `sio issues close <n> --reason not_planned`), then the stage's apply step (`sio change apply`, `vio-docs release`).
