---
id: F-DES-3
title: Suspects and the reviewer's report
status: active
version: 0.2.0
rev: 0
page: FEAT.DES
slot: features
order: 3
source: [SRC-2#UC-DES-07, SRC-2#UC-DES-10]
requires: [F-DES-1]
hash: 1cdf4831b6f0
---

G1: A designer learns which designs a change to the definition puts in doubt, settles each, and reads the UX reviewer's findings on a design.
C1: After a change request is applied, designs that cite the changed items are listed as suspect with the reason.
C2: For each suspect, the designer confirms it still holds, or revises it.
C3: The UX reviewer agent's report on a design lists its findings; each finding is resolved or answered.
AC1: Every design that cites a changed item is listed as suspect with the item it cites (UC-1).
AC2: Confirming a suspect records the confirmation; revising it opens a draft (UC-1).
AC3: The reviewer's report lists findings by design and severity, and each can be marked resolved with a note (UC-2).
N1: Suspects come from `vio-docs suspects --tier design`; repinning is `vio-docs repin`.
