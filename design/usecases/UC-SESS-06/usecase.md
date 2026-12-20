---
id: UC-SESS-06
title: Read a session's transcript and cost
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SESS
persona: [PER-DEV, PER-SOLO, PER-PO]
serves: [F-SESS-5]
realizes: [F-SESS-5.UC-1]
satisfies: [F-SESS-5.AC1, F-SESS-5.AC2, F-SESS-5.AC3, F-SESS-5.AC4]
screens: [SCR-SESS-01, SCR-SESS-02, SCR-CST-01]
source: [SRC-9#cost-gap, SRC-2#UC-CST-01]
hash: c20a93c1b612
pins: [definition@0.2.0]
---

G1: See what a session cost and read what it did, while it runs and after it ended.
P1: A session runs or has ended.
T1: The person looks at the dock header, or selects a row in Agents and chooses Transcript.
S1: The dock header shows the tokens so far and, when pricing is configured, the cost (SCR-SESS-01).
S2: Selecting an ended session in Agents shows its transcript, read-only, with tool calls collapsed, and its token counts by model (SCR-SESS-02).
S3: The person chooses Open cost report; the report opens filtered by this session's issue (SCR-CST-01).
X1: S1 — no pricing configured → tokens only; no price is estimated (F-CST-1.AC4).
X2: S2 — the transcript file is gone → "Transcript not found at <path>"; the totals recorded by the cost client remain.
O1: Nothing is written; the app reads the transcript and the cost client's records.
K1: None.
W1: `vio-cost session` or `sio-cost session` for the current session; `sio-cost report --by issue`; transcripts are at `~/.claude/projects/<folder>/<session>.jsonl`.
