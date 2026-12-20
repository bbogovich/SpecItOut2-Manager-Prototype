---
id: UXQ-1
title: Client commands the apps need that the plugins lack
status: active
version: 0.1.0
rev: 0
maturity: draft
serves: [F-SUITE-5]
source: [SRC-2#client-gaps]
hash: 28bb2c99284b
pins: [definition@0.2.0]
---

Q1: Which missing client commands are needed by the MVP use cases, and who adds them to the plugins?
O1: Compose them in the apps' core from existing commands: the inbox from issue lists per project, the trace from sio-docs output, review maps from git and the ledger.
O2: Add the commands to the plugins first (sio inbox, sio work, sio verdict, sio review map, sio trace, JSON from sio-docs), so agents and apps share them.
R1: O2 for anything that records a decision or a state (verdict, work items, accepted), so agents and people stay under one rule; O1 for read-only views until the commands exist.
