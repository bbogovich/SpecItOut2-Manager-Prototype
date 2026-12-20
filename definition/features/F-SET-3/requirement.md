---
id: F-SET-3
title: Connect a forge and keep its token safe
status: active
version: 0.2.0
rev: 0
page: FEAT.SET
slot: features
order: 3
source: [SRC-2#UC-SET-05, SRC-2#UXD-1, SRC-3]
requires: [F-SUITE-1]
hash: 5fc35e229d3d
---

G1: A person connects the suite to GitHub or Gitea so issues sync with the forge, and the access token is never exposed.
C1: A forge account is added with its host and an access token; the token is held in the macOS Keychain and referred to by name everywhere else.
C2: Before saving, the suite checks the token with a read call and shows which account it acts as and what it may do.
C3: A project's forge choice (GitHub, Gitea, none, or declined) is set and shown through the plugins' client, and a new forge repository can be created for a project.
C4: Moving a project's issues from the local issues branch to a forge shows a dry run first and applies only after agreement.
C5: A rejected, expired or under-scoped token is reported with the failing command and the fix.
AC1: After the token is saved it is found only in the Keychain: it is in no repository file, no settings file shared between projects, no log and no command line (UC-1).
AC2: A token that fails the read check is not saved, and the reason is shown (UC-1).
AC3: A project's forge (github, gitea, none or declined) is visible and can be changed, and the change is made through `sio` (UC-1).
AC4: Creating a forge repository shows owner, name and visibility before it is created and creates it only after agreement (UC-1).
AC5: Moving issues to a forge shows the dry run of what will be created or remapped before applying (UC-1).
AC6: When a token stops working, the person is told which account and which command failed, and no silent fallback to local-only is made (UC-1).
A1: F-SUITE-1
N1: The suite reads and writes forge settings only through `sio config`, `sio issues forge` and `sio issues migrate`, never by editing files (UXQ-1 notes where a command is missing).
