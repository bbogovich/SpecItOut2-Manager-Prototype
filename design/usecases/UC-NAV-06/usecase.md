---
id: UC-NAV-06
title: Act on a notification
status: active
version: 0.1.0
rev: 0
maturity: stub
area: NAV
persona: [all]
serves: [F-NAV-4]
realizes: [F-NAV-4.UC-1]
satisfies: [F-NAV-4.AC1, F-NAV-4.AC2]
screens: [SCR-SHELL-06]
source: [SRC-2#UC-NAV-06]
hash: bc2c38feb1c8
pins: [definition@0.2.0]
---

G1: When a gate arrives, an agent asks, a run fails or a suspect is raised, go straight to it.
T1: A system notification arrives for one of the four events, from any app of the suite.
S1: The person activates the notification; the owning app opens on the item (UC-NAV-11).
