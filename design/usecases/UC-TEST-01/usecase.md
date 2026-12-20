---
id: UC-TEST-01
title: Run a verification item
status: active
version: 0.1.0
rev: 0
maturity: draft
area: TEST
persona: [PER-QA]
serves: [F-TEST-1]
realizes: [F-TEST-1.UC-1]
satisfies: [F-TEST-1.AC1]
source: [SRC-2#UC-TEST-01]
actors: [tester agent]
screens: [SCR-TEST-01, SCR-TEST-02, DLG-SESS-01]
hash: e2510fcd227a
pins: [definition@0.2.0]
---

G1: Follow a verification item's steps against the build and record what happened, with evidence.
P1: The work item is verified by its issues and has verification items; a build of it can be run.
P2: The person acts as QA Tester.
T1: The person opens Verify (⌘4), or the inbox row 'Run item V-7' (SCR-SHELL-06).
S1: The list shows the work item's verification items with their requirement, state and last result (SCR-TEST-01).
S2: The person opens an item; the run view shows the numbered steps, the expected result, the requirement and test case it checks and the build under test (SCR-TEST-02).
S3: The person follows the steps against the build and ticks each step as done; the ticks are kept locally.
S4: The person types what was observed and drops evidence on the item: screenshots, a recording, a log file (SCR-TEST-02).
S5: The person chooses Pass or Fail (UC-TEST-02).
S6: For an item that is not marked manual-only the person may click Run with agent; the tester agent follows the steps in a session and writes its observation and evidence for the person to confirm (DLG-SESS-01).
X1: S2 — no build of the work item is available → a banner says how to build it and the item shows Blocked; nothing is recorded.
X2: S6 — the item was added as manual-only → the button is hidden and the reason is shown.
X3: S4 — the item changed while the person was working (it was replaced) → the run view says so and offers the new item (PAT-9).
O1: Step ticks, observed text and evidence stay as a draft until a result is recorded (UC-TEST-02).
W1: `sio items status --work-item <W>`, run the steps by hand, then `sio items result <item> --outcome pass|fail --observed …`; sdd-verify's tester agent runs steps it can automate.
W2: There is no client command to attach evidence files (UXQ-1); they are stored beside the item's documents and named in the observed text.
