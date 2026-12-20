---
id: UC-DEL-03
title: Decide go or no-go
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DEL
persona: [PER-PO]
actors: [PER-DEV]
serves: [F-DEL-2]
realizes: [F-DEL-2.UC-2]
satisfies: [F-DEL-2.AC2, F-DEL-2.AC3, F-DEL-2.AC4, F-DEL-2.AC5]
screens: [SCR-DEF-07, DLG-GATE-01]
flow: FL-DEL-01
source: [SRC-2#UC-DEL-03, SRC-2#UXD-34]
hash: 397df42d20ca
pins: [definition@0.2.0]
---

G1: Decide go or no-go; a go writes the release record and tags the version.
P1: The candidate has notes and no unresolved blocker, or the person will record an override reason.
T1: The person presses Decide release… in the release view (⌘↩).
S1: The gate sheet opens (DLG-GATE-01) with the version, the work items, the readiness result, the notes and the tag that will be written.
S2: The person chooses Go; the app records the release with the notes file, the person as decider and the tag: `sio release record 1.3.0 --notes-file … --go-by human:ana --tag`.
S3: The release view shows the release as recorded with its tag; the cards of its work items move to Accepted and delivered.
S4: The person chooses No-go instead, with a reason; nothing is recorded and the candidate remains with the reason as a comment on it.
X1: S1 — a blocker remains → Go is disabled; a person may choose Override and give a reason, which `--override` records.
X2: S2 — the tag already exists or the working tree is not clean → the command refuses, the sheet shows why, and nothing is written (PAT-5).
O1: The release record exists under releases/ with the notes, the deciding person and the tag; the record is permanent.
K1: The Release gate. The Product Owner decides and the developer is told; evidence: the readiness result and the notes. Release go/no-go is a person's decision in every review preset.
W1: `sio release check`, then `sio release record 1.3.0 --notes-file releases/draft-v1.3.0.md --go-by human:ana --tag`. A recorded no-go is not in the plugins (UXQ-1); no-go means not running the record.
