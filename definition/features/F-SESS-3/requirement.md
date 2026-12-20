---
id: F-SESS-3
title: A waiting agent is signalled and reachable
status: active
version: 0.2.0
rev: 0
page: FEAT.SESS
slot: features
order: 3
source: [SRC-9#awaiting, SRC-9#permission-cards, SRC-8#trust, SRC-2#UC-IMPL-12]
requires: [F-SESS-1, F-SESS-2]
hash: 6e5bb8a6ee50
---

G1: An agent that waits for a person is signalled to them wherever they are in the suite and is reachable in one step, and the person always makes the decision.
C1: A session waiting for a permission, a question or a trust answer is marked and added to the person's inbox in every app.
C2: From the mark, one action brings the person to that session, ready to answer.
C3: In a terminal session the person answers in the terminal; the app never types into it to answer a trust or permission prompt.
C4: In a chat session, a permission request is shown as a card with the tool and its command, and the person's choice (allow once, allow always, deny) is what is sent back.
C5: The mark clears when the session is working again.
AC1: A session that waits for the person is marked within five seconds in every open app and appears in every app's inbox (UC-1).
AC2: From the mark, one action shows the session ready to answer (UC-1).
AC3: No keystroke the person did not type reaches a session at a trust or permission prompt (UC-1).
AC4: A chat permission card names the tool and the exact command and offers allow once, allow always and deny; nothing else is sent in the person's name (UC-2).
AC5: When the session resumes, the mark and the inbox row disappear without action (UC-1).
A1: F-SESS-2
N1: Claude's own trust and permission prompts are the person's decision; the global rule for apps that launch Claude forbids answering them for the person.
