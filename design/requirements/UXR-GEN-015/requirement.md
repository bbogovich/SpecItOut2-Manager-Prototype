---
id: UXR-GEN-015
title: A requirement shows what it implements, both directions
status: active
version: 0.1.0
rev: 0
maturity: draft
area: GEN
serves: [F-TRC-1]
applies_to: [SCR-SHELL-04]
source: [SRC-2#UXR-GEN-015, SRC-2#UXR-GEN-015]
hash: 2325b18d4ec7
pins: [definition@0.2.0]
---

C1: Each requirement, use case and screen MUST show the items it traces to and the items that trace to it, and MUST warn when a criterion has no covering item.
V1: Open a requirement; both lists are present; remove a covering test, a warning appears.
