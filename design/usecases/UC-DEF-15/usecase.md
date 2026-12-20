---
id: UC-DEF-15
title: Answer an agent's clarification markers on a draft
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DEF
persona: [PER-PO]
actors: [definition-author agent]
serves: [F-DEF-2]
realizes: [F-DEF-2.UC-2]
satisfies: [F-DEF-2.AC1]
screens: [SCR-DEF-02, SCR-SHELL-06]
source: [SRC-2#UC-DEF-15]
hash: 2ccbc93bf43a
pins: [definition@0.2.0]
---

G1: Answer the blocking clarification markers on a draft; the draft cannot be approved until they are answered.
P1: A draft carries at least one clarification marker; its issue is labelled needs-clarification.
T1: The person opens the Inbox row "Answer question on F-12" (SCR-SHELL-06).
S1: Feature detail opens at the first marker; the marker's question, the agent's options and the clause it concerns are shown inline (SCR-DEF-02).
S2: The person types an answer in the marker's field, or picks one of the agent's options; saves it as a comment.
S3: When the last marker is answered the app labels the issue feedback-provided and starts the definition-author agent again; the Inbox row leaves.
S4: The agent revises the draft, removes the markers and returns the issue to ready.
X1: S2 — the person does not know → "Ask someone" shares the marker's link with a stakeholder, who answers as a comment (UC-DEF-09).
X2: S3 — a marker remains → Approve… stays disabled and says "2 questions unanswered".
O1: Each answer is a comment by `human:<alias>`; markers are removed from the draft by the agent, not by the app.
K1: None; but approval is blocked while a marker remains (UC-DEF-04 X1).
W1: `sio issues comments N` shows the agent's question; `sio issues comment N --body "…"`, then `sio issues label N --set feedback-provided`.
