---
id: UC-SET-10
title: Remove a project or close a workspace
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SET
persona: [PER-ADM]
serves: [F-SET-2]
realizes: [F-SET-2.UC-3]
satisfies: [F-SET-2.AC6]
screens: [SCR-SET-02, DLG-CMN-03]
source: [SRC-2#UC-SET-10]
hash: a450b64dfe36
pins: [definition@0.2.0]
---

G1: Take a project out of the local working set, or close a workspace, without touching any repository.
P1: A workspace has the project, or the workspace is to be closed.
T1: The person selects a project in the Workspace manager and clicks Remove from workspace, or selects a workspace and clicks Close workspace (SCR-SET-02).
S1: A confirmation names what will happen: the entry is removed from this machine's list; the repository, branches and issues stay (DLG-CMN-03).
S2: If agent sessions are running in the project, the confirmation lists them and says they will be ended (DLG-CMN-03).
S3: The person clicks Remove; the project leaves the list and the sidebar (SCR-SET-02).
X1: S2 — an agent is waiting for the person → the confirmation names it and offers Answer first.
X2: S3 — the person clicks Cancel → nothing changes.
X3: S1 — the last workspace is closed → the app opens the Welcome window (SCR-SET-01).
O1: The entry is gone from the shared workspace store; the repository is byte-for-byte unchanged.
W1: There is none; to delete the repository use the file system or the forge.
