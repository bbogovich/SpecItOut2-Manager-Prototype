---
id: F-VIBE-5
title: Read what was built and prompt about it
status: active
version: 0.2.0
rev: 0
page: FEAT.VIBE
slot: features
order: 5
source: [SRC-4#14, SRC-4#16]
requires: [F-VIBE-2]
hash: 3d68251d36b5
---

G1: A person reads the prototype's documents as built, sees what changed since they last looked, and turns any item or piece of code they are reading into a prompt.
C1: The documents of the prototype are shown as a browsable site that reflects what is built.
C2: Items changed since the person last looked are marked, with the kind of change.
C3: The changes between two versions of any tier of documents can be listed.
C4: From any document item, clause or line of code, the person can start a prompt with the citation already filled in.
AC1: The site is rebuilt from the documents and shows the current version (UC-1).
AC2: Every item changed since the last look is marked, and the count of changed items is shown (UC-1).
AC3: The changes between two chosen versions of a tier list the items added, changed and retired (UC-1).
AC4: Starting a prompt from an item, clause or line cites it by identifier or by file and line (UC-2).
AC5: The prompt goes to the chat session of the prototype; no editor opens (UC-2).
N1: Built from `vio-docs build`, `vio-docs changes FROM TO --tier T`; "changed since last look" is kept by the app (a local pointer to the documents version).
