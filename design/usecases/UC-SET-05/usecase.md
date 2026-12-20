---
id: UC-SET-05
title: Connect a forge and store the agent token
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SET
persona: [PER-ADM]
serves: [F-SET-3]
realizes: [F-SET-3.UC-1]
satisfies: [F-SET-3.AC1, F-SET-3.AC2, F-SET-3.AC3, F-SET-3.AC4, F-SET-3.AC5, F-SET-3.AC6]
screens: [SCR-SET-03, DLG-CMN-04]
source: [SRC-2#UC-SET-05]
hash: 1b80e1507219
pins: [definition@0.2.0]
---

G1: Let `sio` sync a project's issues with GitHub or Gitea using a scoped token that only the Keychain holds.
P1: A workspace with the project is open; the person has an account on the forge and can create a token with issue and repository scopes.
T1: The person opens Settings > Accounts and forges and clicks Add account (⌘, ) (SCR-SET-03).
S1: The person chooses GitHub or Gitea; for Gitea the host and API base are asked (SCR-SET-03).
S2: The person pastes the token into the secure field; the field never shows it again (SCR-SET-03).
S3: The person clicks Verify; the app calls the forge with the token and shows the account it acts as and its scopes (SCR-SET-03).
S4: The person clicks Save; the token goes into the Keychain and the account row shows only its name and 'Keychain' (SCR-SET-03).
S5: The person selects a project in the accounts list's Projects column and chooses its forge: this account, none, or decline; for a project without a repository, Create repository shows owner, name and visibility (SCR-SET-03).
S6: The person confirms; the project's forge is set and a sync runs (SCR-SET-03).
S7: For a project whose issues are only on the local branch, Move issues to the forge shows the dry run of what would be created and remapped; the person clicks Apply (SCR-SET-03).
X1: S3 — the token is rejected or lacks a scope → the account is not saved; the failing call and the missing scope are shown (DLG-CMN-04, PAT-5).
X2: S5 — the person chooses Decline → the project records that the forge was declined and the app stops asking.
X3: S6 — the forge repository name is taken → the sheet says so and suggests the next free name.
X4: Later — the token expires → the account row turns red; the inbox shows 'Token for <account> stopped working' with Replace token.
O1: The token exists only in the Keychain; `sdd.json` holds only the forge, owner and repository; issues sync through `sio`.
K1: There is no gate; the click on Create repository, Apply and Save is the consent.
W1: `sio config set tokens.<account> keychain:<account>` (after storing the token with `security add-generic-password`), `sio issues forge --create github --owner O --name N --private`, `sio issues migrate --to github --owner O --repo N` (dry run) then `--apply`, `sio issues sync`.
