---
id: UC-DEF-09
title: Comment as a contributing stakeholder
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DEF
persona: [PER-PO]
serves: [F-DEF-2]
realizes: [F-DEF-2.UC-4]
satisfies: [F-DEF-2.AC6]
screens: [SCR-DEF-02, DLG-CMN-02]
source: [SRC-2#UC-DEF-09]
hash: 9617617ea147
pins: [definition@0.2.0]
---

G1: Comment on a feature the person does not own, so that the owner sees the view without it changing the feature's state.
P1: A feature or change request is under review and the person is a stakeholder of the project but not its owner.
T1: The person opens the feature (deep link, board) and selects a clause or the feature as a whole.
S1: Feature detail opens; the person chooses Comment… on a clause (SCR-DEF-02).
S2: The comment composer opens (DLG-CMN-02); the person writes the comment and chooses Post.
S3: The comment is recorded on the issue under the person's name; the owner sees it in the Inbox as "New comment on F-12".
X1: S1 — the person is the owner → the composer also offers Request revision (UC-DEF-03).
X2: S2 — the person presses Approve… → the control is not shown; the gate belongs to the owner.
O1: The comment is stored with its author and acting role; the feature's state is unchanged.
K1: None. Only the owning Product Owner decides.
W1: `sio issues comment N --body "…" --actor human:ben`.
