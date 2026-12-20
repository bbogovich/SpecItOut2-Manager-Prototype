---
id: UC-VIBE-07
title: Prompt about an item or code element
status: active
version: 0.1.0
rev: 0
maturity: draft
area: VIBE
persona: [PER-PROTO]
serves: [F-VIBE-5]
realizes: [F-VIBE-5.UC-2]
satisfies: [F-VIBE-5.AC4, F-VIBE-5.AC5]
screens: [DLG-VIBE-03, SCR-VIBE-03, SCR-VIBE-02]
source: [SRC-4#16, SRC-10#annotations]
hash: a26acc665ffa
pins: [definition@0.2.0]
---

G1: Start a prompt about the exact sentence, requirement or line of code being read, with the citation filled in.
P1: The person is reading a page in the site, or a source file in a code view; the prototype is not frozen.
T1: The person selects a block or a line and clicks Prompt about this (⌥⌘A), or uses the context menu (SCR-VIBE-03).
S1: The sheet shows what is cited: an item and clause such as "R-SHOT-004 C2", or a file and line range such as "Sources/ShotList/ShotStore.swift:84-97", with the text quoted (DLG-VIBE-03).
S2: The person types what they want, such as "show the scene number too"; they may add more citations (DLG-VIBE-03).
S3: The person clicks Send to the chat session; the prompt, with the citations at its start, is typed into the session of the Prompt view; the app switches to that view (SCR-VIBE-02).
S4: The session handles it as in UC-VIBE-02 (SCR-VIBE-02).
X1: S3 — the chat session is working on another prompt → the prompt waits in a list "Waiting to send" in the sheet's place and is sent when the session is idle.
X2: S1 — the line is in a generated or vendored file → the sheet warns and cites the owning document item if there is one.
X3: T1 — the prototype is frozen → the action is not offered (UXR-VIBE-002).
O1: The prompt is recorded in the chat session; any resulting issue quotes it, citation included.
K1: No gate; the sheet never edits the code (UXR-VIBE-001).
W1: Type into the Claude session: "About R-SHOT-004 C2: show the scene number too"; for code, "About Sources/ShotList/ShotStore.swift:84-97: …".
