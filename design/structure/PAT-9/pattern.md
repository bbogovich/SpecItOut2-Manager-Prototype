---
id: PAT-9
title: Freshness and changed-meanwhile
status: active
version: 0.1.0
rev: 0
maturity: draft
serves: [F-SUITE-5]
source: [SRC-2#interaction-patterns, SRC-2#integrations]
hash: 1e6415f3c842
pins: [definition@0.2.0]
---

R1: The apps watch each project's .specitout folder, the issues branch, the docs worktree and the git refs, and re-read only what changed; ⌘R re-reads everything.
R2: A view knows the version it shows; when the item changes underneath, a "Changed meanwhile" strip offers Show changes and Reload.
R3: An edit in progress over a changed item offers Compare, Keep mine and Discard mine; a stale write is refused by the client and shown with PAT-5.
R4: No locks are taken by the apps; the clients' own locks are respected and shown.
