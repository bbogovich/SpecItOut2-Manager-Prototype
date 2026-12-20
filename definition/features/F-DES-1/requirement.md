---
id: F-DES-1
title: Design feature by feature in mockitdown
status: active
version: 0.2.0
rev: 0
page: FEAT.DES
slot: features
order: 1
source: [SRC-2#UC-DES-01, SRC-2#UC-DES-03, SRC-6#s11]
requires: [F-SUITE-1]
hash: aaee61d27309
---

G1: A UX designer works on one feature at a time and draws its screens, flows and components in mockitdown, as a canvas, as a prompt or as source, over one file.
C1: A feature is picked and shows its acceptance criteria, its existing designs and its pending design issues together.
C2: A new design for a feature starts as a design issue with the feature already assigned.
C3: A design is one mockitdown file that can be edited as a canvas, by prompting an agent or as text, and the three views always agree.
C4: Every edit is a draft tied to an issue; the stored design changes only when a change is applied.
AC1: Picking a feature shows its criteria, designs and pending issues without opening anything else (UC-1).
AC2: Starting a new design files a design issue naming the feature (UC-1).
AC3: An edit in any of the three views shows at once in the other two (UC-1).
AC4: No edit changes the stored design before the change is submitted and applied (UC-1).
N1: `sio change start|record|apply` on the design tier; `sio-mockit` does not exist yet, so checking and rendering use `mockitdown check`.
