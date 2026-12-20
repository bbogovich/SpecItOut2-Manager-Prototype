---
id: UXR-DEF-002
title: An approved feature changes only by change request
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DEF
serves: [F-DEF-1, F-DEF-2]
applies_to: [SCR-DEF-02, DLG-DEF-02]
source: [SRC-2#UC-DEF-05, SRC-2#UXD-19]
hash: 808f3535c56f
pins: [definition@0.2.0]
---

C1: The wording of an approved feature MUST change only through a change request that is approved and applied; the wording MUST be read-only in the feature detail after approval.
C2: Editing an approved feature in place MUST offer to file a change request from the edit and MUST NOT write to the approved wording.
C3: A revision MUST name the criteria it supersedes before it can be filed.
V1: Open an approved feature; every clause has no edit control, and Edit as change request… files a request.
V2: File a revision with no superseded criterion: the action is disabled and the checker refuses the same request from the command line.
