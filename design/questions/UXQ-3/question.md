---
id: UXQ-3
title: Where the Product Owner tries a build
status: active
version: 0.1.0
rev: 0
maturity: draft
serves: [F-SUITE-1]
source: [SRC-2#UC-TEST-04]
hash: 4bc1d1a43a1c
pins: [definition@0.2.0]
---

Q1: Acceptance items need the PO to run the build; SpecItOut owns acceptance but builds and runs live in BuildItOut. Where does the PO run it?
O1: SpecItOut asks BuildItOut to build and launch the work item's build, and records the result back in SpecItOut.
O2: SpecItOut runs a build command itself from the implementation project's sdd.json.
R1: O1, so building stays in one app; with BuildItOut missing, SpecItOut shows the build command.
