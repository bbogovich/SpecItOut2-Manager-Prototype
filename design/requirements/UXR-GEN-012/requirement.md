---
id: UXR-GEN-012
title: Failures name the command
status: active
version: 0.1.0
rev: 0
maturity: draft
area: GEN
serves: [F-GEN-2]
applies_to: [DLG-CMN-04]
source: [SRC-2#UXR-GEN-012, SRC-2#PAT-5]
hash: d3465b7bd187
pins: [definition@0.2.0]
---

C1: Every failure MUST name the command that failed, show its output on request and offer Retry, Show log and, for setup problems, Fix setup; failures MUST NOT appear as an anonymous alert.
V1: Force a failing `sio` call; the banner names it with Retry and Show log.
