---
id: UC-VIBE-05
title: Answer a parked question
status: active
version: 0.1.0
rev: 0
maturity: draft
area: VIBE
persona: [PER-PROTO]
serves: [F-VIBE-4]
realizes: [F-VIBE-4.UC-1]
satisfies: [F-VIBE-4.AC1, F-VIBE-4.AC2, F-VIBE-4.AC3, F-VIBE-4.AC4]
screens: [DLG-VIBE-01, SCR-SHELL-06, SCR-VIBE-01]
source: [SRC-4#14, SRC-4#vibe-answer]
hash: 279201d62eb1
pins: [definition@0.2.0]
---

G1: Answer the question an agent parked so its issue rejoins the queue and the issues behind it are released.
P1: At least one issue has the label `needs-clarification` with a question comment.
T1: A row "Answer #44" in the Inbox (⇧⌘I), a badge on the Run view's failed entry, or a notification (SCR-SHELL-06).
S1: The person opens the row; the answer sheet shows the issue title, the agent's question as it commented it, the options the agent offered, and the issues waiting behind it (DLG-VIBE-01).
S2: The person picks an option or types an answer; they may open the cited documents from the sheet (DLG-VIBE-01).
S3: The person clicks Answer and re-queue; the app records the answer as a comment under the person's identity (DLG-VIBE-01).
S4: The issue's label moves to `feedback-provided` and then `ready`; the issue is queued again as planned; the issues blocked behind it return to waiting (SCR-VIBE-01).
S5: The Inbox row leaves; if the run is playing, the entry is taken in its turn (SCR-VIBE-01).
X1: S2 — the answer changes what was defined (not just clarifies) → the sheet offers "Also prompt a change" which sends the answer to the chat session for UC-VIBE-02; the issue stays parked until the person confirms.
X2: S3 — someone answered it meanwhile → the sheet shows "Answered 2 min ago by ben" and offers Close (PAT-9).
X3: S1 — several questions wait → Next question moves through them in queue order.
O1: A comment with the answer exists on the issue with the actor `human:<alias>`; the issue is `ready` with a planned entry.
K1: No approval is involved; the answer is the person's decision on content only.
W1: `vio issues list --label needs-clarification`, `vio issues comments <id>`, then the `vibe-answer` skill: `vio issues comment <id> --body "…"`, labels to `feedback-provided` then `ready`, `vio issues enqueue --action implement --plan <id>`.
