---
id: UXR-GEN-001
title: The apps are optional
status: active
version: 0.1.0
rev: 0
maturity: draft
area: GEN
serves: [F-GEN-1]
source: [SRC-2#UXR-GEN-001]
hash: 34fa10affc1c
pins: [definition@0.2.0]
---

C1: Every action an app takes MUST be one the plugins' commands can take, so a project works without the apps; an app MUST NOT hold project state that the commands cannot read.
V1: Delete the app's local data and run `sio issues list`; every project state is unchanged.
