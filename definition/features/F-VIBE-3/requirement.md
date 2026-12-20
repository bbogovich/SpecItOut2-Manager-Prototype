---
id: F-VIBE-3
title: Run the queue with health in the loop
status: active
version: 0.2.0
rev: 0
page: FEAT.VIBE
slot: features
order: 3
source: [SRC-4#14, SRC-4#16, SRC-4#vibe-run, SRC-4#vibe-status]
requires: [F-VIBE-2]
hash: ecdfd70df87f
---

G1: A person starts the queue and watches the prototype being built one issue at a time, stops it when they want, and always sees whether the code is healthy.
C1: The run has the states stopped, playing, pausing and interrupted; the person can play, pause and stop it.
C2: Each issue is handed to a separate fresh agent that sees only that issue and the documents it cites.
C3: An issue is finished only when its tests pass, the documents check cleanly, and its commits carry the trailers that link them to the issue and the documents.
C4: While code health is red, feature issues are held back with the reason shown; refactor issues still run, and the person may let the run continue anyway.
C5: An issue that fails, or parks a question, is shown with the reason, and the person is notified.
C6: Run state, queue, health, audit state and recent document changes can be read in five lines.
AC1: Playing starts the next planned issue in its own fresh agent session, and a second issue never shares that session (UC-1).
AC2: Pausing lets the current issue finish and takes no further issue; stopping ends the run, and the issue in progress is shown as interrupted until the person resumes or cancels it (UC-1).
AC3: An issue is closed only after tests, document check and commit trailers hold; otherwise it is shown failed with the reason (UC-1).
AC4: When code health is red, a feature issue is not started and is shown as held back with the health reason, unless the person chose to continue anyway (UC-1).
AC5: When the application or machine stops during a run, the run is shown interrupted on the next opening, and nothing restarts until the person has looked (UC-1).
AC6: The five-line status names run state, queue counts, code health, audit due and the documents changed since the last look (UC-2).
AC7: Health shows the audit due state and the files changed most often (UC-2).
N1: Built by `vio run`, `vio health`, `vio commit`; the app is the player and starts one headless session per issue (VIO open question V1).
