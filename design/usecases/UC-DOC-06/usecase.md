---
id: UC-DOC-06
title: Re-anchor or drop stale annotations
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DOC
persona: [all]
serves: [F-DOC-4]
realizes: [F-DOC-4.UC-1]
satisfies: [F-DOC-4.AC1, F-DOC-4.AC2, F-DOC-4.AC3]
screens: [SCR-DOC-02, SCR-DOC-01]
source: [SRC-10#drift, SRC-8#anchors]
hash: 11fd367a0a16
pins: [definition@0.2.0]
---

G1: Keep my marks true after the document changes: re-anchor the ones that moved, deal with the rest.
P1: Marks exist on pages whose source changed.
T1: The app rebuilds a page and compares each mark with the new text; or the person opens the list and sees "3 need attention".
S1: A mark whose block text is unchanged but moved keeps its place and is quietly updated (the person sees nothing).
S2: A mark whose text changed slightly shows "text changed" on the list with the original quote and the nearest match (SCR-DOC-02).
S3: The person chooses Re-anchor to the nearest match, Pick another passage, or Drop.
S4: A mark whose text is gone shows "text gone" with the original quote; the person picks another passage or drops it.
X1: S1 — a filed mark (an issue) on a passage that changed → the issue is not edited; the list shows "issue #58 refers to a passage that has changed" with the comparison.
X2: S2 — two near matches → the list offers both with their context.
O1: A re-anchored mark records the new anchor and keeps its original quote; a dropped mark is removed from the local store (a filed issue is never removed by this).
K1: None.
W1: There is no command; `vio-docs locate "<quote>"` / `sio-docs locate "<quote>"` finds where a text now is.
