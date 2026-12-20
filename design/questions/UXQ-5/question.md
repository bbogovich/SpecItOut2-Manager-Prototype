---
id: UXQ-5
title: BuildItOut and VibeItOut converging
status: active
version: 0.1.0
rev: 0
maturity: draft
serves: [F-SUITE-1]
source: [SRC-4#s16, SRC-11]
hash: 04a6dabfd344
pins: [definition@0.2.0]
---

Q1: Both apps run a queue of issues with one fresh agent per issue; should they become one app with two project kinds?
O1: Keep them separate: a prototype has no gates, reviews or verification; a VibeItOut window stays simple.
O2: Merge them: one Queue and Sessions implementation, with the prototype hiding what it lacks.
R1: O1 for now; the shared kit already shares the queue view and the agent dock, so merging later stays cheap.
