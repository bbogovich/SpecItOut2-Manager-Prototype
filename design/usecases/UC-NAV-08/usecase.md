---
id: UC-NAV-08
title: Decide chained gates in one sitting
status: active
version: 0.1.0
rev: 0
maturity: draft
area: NAV
persona: [PER-SOLO]
serves: [F-NAV-1]
realizes: [F-NAV-1.UC-2]
satisfies: [F-NAV-1.AC5]
screens: [SCR-SHELL-06, DLG-GATE-01]
flow: FL-GATE-01
source: [SRC-2#UC-NAV-08]
hash: 3033ccad9d1f
pins: [definition@0.2.0]
---

G1: When consecutive gates fall to the same person, decide them in one sitting while each still writes its own record.
P1: The person acts in a role (or all their roles) that owns several waiting gates; at least two of them are in order, such as the Define gate and the Design gate of one feature.
T1: The person opens a gate with Decide… (⌘↩) from the Inbox (UC-NAV-02).
S1: The gate sheet shows step 1 of N and lists the following gates as numbered steps (DLG-GATE-01).
S2: The person decides step 1 with its evidence in view.
S3: The sheet moves to step 2 and shows its own evidence; step 2's evidence reflects the result of step 1.
S4: The person decides each remaining step; at any step they may choose "Stop here"; the remaining gates stay in the Inbox.
S5: The sheet closes after the last step and the inbox shows what remains.
X1: S3 — step 1 was sent back or rejected → later steps that depended on it are removed from the sheet and stay in the inbox as blocked.
X2: S3 — a later gate belongs to another person or another app → the chain ends before it, with a note naming who or what is next.
X3: S2 — the item changed since the sheet opened → the step shows "Changed meanwhile" and must be reviewed (PAT-9).
O1: Each step is recorded as its own decision, with the person, the role and the evidence seen; chaining is a convenience only.
K1: No step is decided together with another; one control, one decision (UXR-GEN-005).
W1: Each gate is its own `sio issues label <n> --set approved --actor human:<alias>`; chain order follows the stages.
