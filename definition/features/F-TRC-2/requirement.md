---
id: F-TRC-2
title: Gaps and suspects
status: active
version: 0.2.0
rev: 0
page: FEAT.TRC
slot: features
order: 2
source: [SRC-2#UC-TRC-03, SRC-2#UC-TRC-04]
requires: [F-TRC-1]
hash: f69322675b80
---

G1: A person finds what is not covered and what an upstream change put in doubt, and settles it.
C1: Gaps are listed: requirements with no test, features with no design, issues with no governing requirement.
C2: Suspects are listed: items whose cited upstream item changed after they were last reviewed.
C3: The owner of a suspect confirms it still holds, which records the reason, or opens work to revise it.
C4: Agents propose; only a person confirms a suspect.
AC1: Every requirement without a test case appears in the gap list (UC-1).
AC2: Every item the plugin lists as a suspect appears once, under its owner (UC-2).
AC3: Confirming a suspect records who confirmed it, when and why, and removes it from the list (UC-2).
AC4: No agent command confirms a suspect (UC-2).
A1: F-TRC-1
N1: `vio-docs suspects --json` / `sio-docs suspects --json` list suspects; `repin` confirms.
