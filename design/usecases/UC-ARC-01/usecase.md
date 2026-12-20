---
id: UC-ARC-01
title: Work the architect queue
status: active
version: 0.1.0
rev: 0
maturity: draft
area: ARC
persona: [PER-ARC]
serves: [F-ARC-1]
realizes: [F-ARC-1.UC-1]
satisfies: [F-ARC-1.AC1]
screens: [SCR-ARC-01]
source: [SRC-2#UC-ARC-01]
hash: 75bb703c9245
pins: [definition@0.2.0]
---

G1: See every work item waiting on the architect and choose the next.
P1: A workspace is open; the person holds the Architect role in at least one project.
T1: ArchItOut opens on the Queue view (⌘1).
S1: The queue lists designs awaiting a verdict, features open for an optional evaluation, features awaiting architect review (with their pending specification issues and whether the impact analysis has run), items to declare spec-ready, and architecture items (SCR-ARC-01).
S2: The architect selects a row; the inspector shows its evidence and the action it needs (SCR-ARC-01).
S3: The primary action opens the owning screen: verdict (SCR-ARC-02), review (SCR-ARC-04), spec-ready (DLG-ARC-04) (SCR-ARC-01).
X1: S1 — nothing waits → "Nothing waits on you as Architect" and what agents are doing.
X2: S3 — the row's decision is the Product Owner's (the design gate) → "Open in SpecItOut".
O1: Nothing is recorded by looking.
W1: `sio issues list --label ready` per design-tier project; `sio-docs ...`; the app composes the queue (UXQ-1).
