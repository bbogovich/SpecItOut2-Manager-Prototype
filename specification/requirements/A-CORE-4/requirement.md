---
id: A-CORE-4
title: Project watcher
status: active
version: 0.2.0
rev: 0
page: ARCH
slot: elements
order: 4
requires: [A-CORE-2]
realizes: [F-SUITE-2, F-SUITE-5]
hash: 3f531160d937
---

C1: The project watcher SHALL watch each open project's .specitout folder, issues worktree, docs worktree and git refs and SHALL report which kinds of state changed.
C2: The project watcher SHALL re-read only the state a change affects, through the client adapter.
C3: The project watcher SHALL make a change made outside the apps visible within five seconds.
V1: A label set from a terminal appears in a running app within five seconds.
