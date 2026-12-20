---
id: UXR-GEN-004
title: Status is derived
status: active
version: 0.1.0
rev: 0
maturity: draft
area: GEN
serves: [F-GEN-1]
source: [SRC-2#UXR-GEN-004, SRC-2#UXD-5]
hash: f483d1a5b512
pins: [definition@0.2.0]
---

C1: Every status an app shows MUST be derived from labels, queue entries and repository state, and MUST be read-only; no control MAY set a status by dragging or editing a field.
V1: Compare each status shown with the plugin command that reports it; they agree.
