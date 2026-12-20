---
id: UC-VIBE-03
title: Plan from a document
status: active
version: 0.1.0
rev: 0
maturity: draft
area: VIBE
persona: [PER-PROTO]
actors: [prototype-planner agent]
serves: [F-VIBE-2]
realizes: [F-VIBE-2.UC-2]
satisfies: [F-VIBE-2.AC6]
screens: [SCR-VIBE-02, SCR-VIBE-01]
source: [SRC-4#14, SRC-4#vibe-plan]
hash: 8e71bda787d4
pins: [definition@0.2.0]
---

G1: Turn a document the person already has into an ordered plan of ready issues grouped in milestones, and queue them.
P1: A prototype is open and not frozen; the person has a document (brief, notes, an exported message).
T1: The person drops the file on the Prompt view or chooses Plan from a document… in the Prompt view's menu.
S1: The app shows the file name and asks for a title for the source and whether the plan is for the definition, design or both tiers (SCR-VIBE-02).
S2: The chat session runs the `vibe-plan` skill; the source is taken in as a numbered source record ING-n (SCR-VIBE-02).
S3: The prototype-planner agent writes the plan beside the source; the session turns it into definition, design and specification items as in UC-VIBE-02 (SCR-VIBE-02).
S4: The session files the issues at `ready` with a milestone per step, such as "S1: Core list", and with dependencies between them (SCR-VIBE-02).
S5: The Run view shows the issues as planned entries in plan order, grouped by milestone (SCR-VIBE-01).
X1: S2 — the file is not text the plugin can read → the app offers conversion and says which format; nothing is taken in.
X2: S4 — a dependency cycle is found → the session reports it in the chat and files nothing for the cycle until the person says which edge to drop.
O1: A source record ING-n exists; the issues are planned entries with milestones and `depends-on` links.
K1: No gate (UXR-VIBE-003).
W1: `vio source ingest --file brief.pdf --title "ShotList brief"` then, in the session, the `vibe-plan` skill; issues are made with `--milestone "S1: Core list" --depends-on 41 --label ready` and queued with `vio issues enqueue --action implement --plan <ids>`.
