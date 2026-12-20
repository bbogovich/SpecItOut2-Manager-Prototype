---
id: UC-ARC-06
title: Run the architect review
status: active
version: 0.1.0
rev: 0
maturity: draft
area: ARC
persona: [PER-ARC]
actors: [spec-author, architecture-author, architecture-reviewer agents]
serves: [F-ARC-2]
realizes: [F-ARC-2.UC-1]
satisfies: [F-ARC-2.AC1]
screens: [SCR-ARC-01, SCR-ARC-04]
source: [SRC-2#UC-ARC-06]
hash: 89d5e477b403
pins: [definition@0.2.0]
---

G1: Run the architect review on a flagged feature when the architect chooses.
P1: A feature is flagged for architect review and its parent issue exists.
T1: Run review on the row in the queue (SCR-ARC-01).
S1: The app opens an agent session in the specification repository with the review skill and the parent issue (SCR-ARC-04).
S2: The skill creates or amends the requirement sub-issues and analyses impact on the architecture and data model with integrity checks (SCR-ARC-04).
S3: The Review view shows the progress and the result as it arrives (SCR-ARC-04).
X1: S1 — the plugins have no architect-review skill yet → the app says "needs a client command not yet in the plugins (UXQ-1)" and offers `sdd-architect` instead.
O1: Requirements and the architecture draft are written; nothing is approved.
W1: `sdd-architect` skill in a session (agents spec-author, architecture-author, architecture-reviewer); `sdd-architect-review` is not built (UXQ-1).
