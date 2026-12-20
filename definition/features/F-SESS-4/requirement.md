---
id: F-SESS-4
title: Start agent work from an item by prompt file
status: active
version: 0.2.0
rev: 0
page: FEAT.SESS
slot: features
order: 4
source: [SRC-8#hand-off, SRC-10#review-batches, SRC-9#sentinel]
requires: [F-SESS-1]
hash: 3b5ce0dbcfe7
---

G1: Starting agent work on an item hands the work over in a file the agent reads, so nothing depends on keystrokes timed into a terminal.
C1: The instruction for an item (which skill, which item, which files) is written to a prompt file and the session is told to read it.
C2: A session at a trust question, or not at its input, receives nothing until it is ready.
C3: The person can read the prompt before it is sent.
C4: The prompt file stays for audit and is linked from the session.
C5: The agent can report completion in a way the app reads (a result file or the item's state), so the app learns when the work ended.
AC1: Starting work on an item creates a prompt file naming the item and the plugin skill; the session receives one line pointing at that file (UC-1).
AC2: While a session waits at a trust question, no prompt is sent to it (UC-1).
AC3: The person can open the prompt before it is sent and cancel (UC-1).
AC4: When the agent finishes, the session's task shows the result and the item shows its resulting state (UC-1).
A1: F-SESS-1
N1: The original SpecItOut app typed "/clear" and an instruction with fixed pauses; this feature replaces that.
