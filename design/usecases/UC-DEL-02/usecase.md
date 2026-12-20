---
id: UC-DEL-02
title: Review release notes
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DEL
persona: [PER-PO]
actors: [release-scribe agent]
serves: [F-DEL-2]
realizes: [F-DEL-2.UC-1]
satisfies: [F-DEL-2.AC1]
screens: [SCR-DEF-07]
source: [SRC-2#UC-DEL-02]
hash: 67e3a8ad1f67
pins: [definition@0.2.0]
---

G1: Read the release notes the agent drafted and adjust them.
P1: A release candidate exists.
T1: The person selects the Notes tab in the release view (SCR-DEF-07).
S1: The notes are shown in an editor with the preview beside it; the agent's draft groups changes by work item with the criteria they satisfy.
S2: The person edits wording, or asks the release-scribe agent for a rewrite with a comment; the agent redrafts.
S3: The notes are saved as the candidate's notes file in the working tree (not yet a release).
X1: S1 — no notes yet → the person chooses Draft notes and the agent starts.
O1: A notes file exists with the person as editor; the release is not yet recorded.
K1: None.
W1: The skill sdd-deliver with the release-scribe agent; edit `releases/draft-v1.3.0.md`.
