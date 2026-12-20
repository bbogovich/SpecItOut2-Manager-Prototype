---
id: UC-NAV-10
title: Read the post-run digest of an automatic flow
status: active
version: 0.1.0
rev: 0
maturity: stub
area: NAV
persona: [PER-SOLO]
actors: [agent]
serves: [F-NAV-1]
realizes: [F-NAV-1.UC-4]
satisfies: [F-NAV-1.AC7]
screens: [SCR-SHELL-06]
source: [SRC-2#UC-NAV-10]
hash: 3cbd54c85b2b
pins: [definition@0.2.0]
---

G1: After an unattended run, see what ran, which checks passed and what waits in the queues.
T1: The person opens the Inbox after an unattended run.
S1: A digest at the top lists the sessions that ran, their results and the decisions now waiting (SCR-SHELL-06).
