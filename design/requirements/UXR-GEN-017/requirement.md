---
id: UXR-GEN-017
title: Every app shows the same workspace, inbox and agents
status: active
version: 0.1.0
rev: 0
maturity: draft
area: GEN
serves: [F-SHELL-1]
applies_to: [SCR-SHELL-01, SCR-SHELL-02, SCR-SHELL-06]
source: [SRC-11#UXD-1, SRC-11#UXD-3]
hash: 58452b1c96a1
pins: [definition@0.2.0]
---

C1: Every app of the suite MUST open on the same workspaces, show the same inbox count and rows, and list the same running agent sessions, within five seconds of any change in any app.
C2: Every app MUST provide the shared parts: sidebar, inbox, Acting as, quick open, agent dock (APP-6).
V1: Decide a gate in SpecItOut; the inbox of BuildItOut drops the row within five seconds.
V2: Start an agent in BuildItOut; the Agents section of SpecItOut lists it.
