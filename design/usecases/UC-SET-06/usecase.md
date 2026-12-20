---
id: UC-SET-06
title: Manage roles and identities for a project
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SET
persona: [PER-ADM]
serves: [F-SET-4]
realizes: [F-SET-4.UC-1]
satisfies: [F-SET-4.AC1, F-SET-4.AC3, F-SET-4.AC4]
screens: [SCR-SET-04]
source: [SRC-2#UC-SET-06]
hash: aa7082cd96a7
pins: [definition@0.2.0]
---

G1: Say who holds which role in a project, by handle, with real identities kept private.
P1: A project is in the workspace; the person holds the right to change `sdd.json`.
T1: The person chooses Project settings from the project's context menu or ⌥⌘, in the sidebar (SCR-SET-04).
S1: The sheet lists the roles of the project (Product Owner, Architect, Scrum Master, Developer, Reviewer, QA, Designer) with the handles that hold each (SCR-SET-04).
S2: The person clicks the plus beside a role and types or chooses a handle from the organization's aliases (SCR-SET-04).
S3: The person removes a handle with the minus beside it; a role may be left empty if the project does not use it (SCR-SET-04).
S4: The footer shows the change to `sdd.json` as a diff (SCR-SET-04).
S5: The person clicks Save; the change is committed with the acting alias (SCR-SET-04).
S6: The sheet shows the roles the signed-in alias now holds; these are the choices of Acting as (APP-6).
X1: S2 — the handle is not in the organization's aliases → the field offers Add alias, which opens the organization pane (SCR-SET-06).
X2: S5 — no handle is left on a role that the project's review policy requires → the Save button names the gate that would have no decider and stays disabled.
X3: S5 — the commit fails → the failing command and its output are shown (DLG-CMN-04).
O1: `sdd.json` lists the handles per role; the commit records who changed them; no real name or email is written.
K1: A signed approval for role changes comes later (UC-SET-12).
W1: Edit `roles` in `.specitout/sdd.json` and commit; there is no `sio roles` command yet (UXQ-1).
