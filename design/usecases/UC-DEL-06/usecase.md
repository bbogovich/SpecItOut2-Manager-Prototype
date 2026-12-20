---
id: UC-DEL-06
title: Assemble the release candidate
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DEL
persona: [PER-PO]
actors: [release-scribe agent]
serves: [F-DEL-2]
realizes: [F-DEL-2.UC-1]
screens: [SCR-DEF-07]
source: [SRC-2#UC-DEL-06]
hash: 37b243c7c01a
pins: [definition@0.2.0]
---

G1: Add the accepted work items and fixes since the last release to a candidate, which the readiness report then checks.
P1: At least one work item is accepted since the last release.
T1: The person chooses New release candidate in the release view.
S1: The candidate dialog proposes the next version from the change kinds (patch for fixes, minor for features) and lists accepted work items and closed bugs since the last tag (SCR-DEF-07).
S2: The person unticks any item to leave it out; the readiness result updates.
S3: The candidate is saved as an open candidate; the release-scribe agent drafts notes (UC-DEL-02).
X1: S1 — nothing has been accepted → "Nothing to release" and the last release.
O1: A candidate exists in the working tree; no record or tag yet.
K1: None.
W1: `sio release check --since v1.2.0`; the version is chosen by hand.
