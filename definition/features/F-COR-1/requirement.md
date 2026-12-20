---
id: F-COR-1
title: Triage and diagnose bugs to the layer at fault
status: active
version: 0.2.0
rev: 0
page: FEAT.COR
slot: features
order: 9
source: [SRC-2#UC-COR-01, SRC-2#UC-COR-02]
requires: [F-SUITE-1]
hash: c73520b7ce95
---

G1: A developer decides, for each bug, whether it is real, how urgent it is and which layer is at fault.
C1: Bugs at triage are listed with their trace and evidence, confirmed or rejected, prioritized and assigned to a work item.
C2: A diagnosis names the layer at fault (code, specification, architecture, design or definition) and records the analysis and the requirements involved.
C3: A bug reaches diagnosed only with requirement references and an analysis comment.
AC1: Every bug at triage is listed with the item that found it and its evidence (UC-1).
AC2: A diagnosis cannot be recorded without a layer, an analysis and at least one requirement reference (UC-2).
AC3: A bug diagnosed to the code layer becomes ready for a fix; any other layer holds the bug until its correction is approved (UC-2).
A1: F-TEST-2
