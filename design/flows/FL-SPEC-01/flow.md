---
id: FL-SPEC-01
title: Specification change set
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SPEC
serves: [F-SPEC-1, F-SPEC-2, F-SPEC-4]
realizes: [UC-SPEC-01, UC-SPEC-02, UC-SPEC-04]
source: [SRC-2#UC-SPEC-04, SRC-2#UXD-33]
hash: 5b26d0eca98e
pins: [definition@0.2.0]
---

N1: start "Definition applied; requirements pushed" [SCR-SPEC-02] → N2
N2: action "Maintainer sees the batch and takes it into drafting" [SCR-SPEC-02] → N3
N3: agent "spec-author drafts clauses, prose and test cases on a working branch" [SCR-SESS-01] → N4
N4: agent "spec-reviewer reviews; checker validates" → N5
N5: action "Maintainer refines the drafts against the base" [SCR-SPEC-03] → N6
N6: decision "All drafts ready and the check clean?" → N7 "yes" | N5 "no"
N7: action "Architect opens the change set" [SCR-SPEC-03] → N8
N8: gate "Specify gate: approve change set" [DLG-GATE-01] → N9
N9: agent "sdd-apply writes change records, raises the version, rebuilds the site" [SCR-SESS-01] → N10
N10: action "Architect declares the specification ready for implementation" [SCR-ARC-04] → N11
N11: end "Specification version moved; implementation told"
