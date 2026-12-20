---
id: UC-VIBE-04
title: Run the queue
status: active
version: 0.1.0
rev: 0
maturity: draft
area: VIBE
persona: [PER-PROTO]
actors: [prototype-implementer agent]
serves: [F-VIBE-3]
realizes: [F-VIBE-3.UC-1]
satisfies: [F-VIBE-3.AC1, F-VIBE-3.AC2, F-VIBE-3.AC3, F-VIBE-3.AC4, F-VIBE-3.AC5]
screens: [SCR-VIBE-01, SCR-SESS-01]
source: [SRC-4#14, SRC-4#16, SRC-4#vibe-run]
hash: ea3882ca3375
pins: [definition@0.2.0]
---

G1: Build the queued issues one fresh agent at a time, and keep control: play, pause and stop, with the reason for anything that does not finish.
P1: A prototype is open and not frozen; at least one issue is planned or ready.
T1: The person opens the Run view (⌘2) and clicks Play (⌥⌘P).
S1: The app starts the run: the state shows "playing" with the run id and the time (SCR-VIBE-01).
S2: The app takes the next planned entry whose dependencies are done and hands it to a fresh prototype-implementer session that sees only that issue and the documents it cites; the entry shows in-progress, and the session appears in the dock as "Runner · #41" (SCR-VIBE-01, SCR-SESS-01).
S3: The implementer writes the tests first, the code, and the document changes; it checks that tests pass and the documents check passes (SCR-SESS-01).
S4: The implementer makes the linked commits; the entry shows done and the issue closed, and the run takes the next entry (SCR-VIBE-01).
S5: The person clicks Pause (⌥⌘.); the state shows "pausing" until the current issue finishes, then "stopped" (SCR-VIBE-01).
S6: The person clicks Stop; the state shows "stopped" and the current runner is ended; its issue shows interrupted until resumed or cancelled (SCR-VIBE-01).
X1: S2 — code health is red → feature entries show "held back: health red" and are not handed out; refactor entries still run; Play with "Continue anyway" lets features run (SCR-VIBE-01, UC-VIBE-08).
X2: S3 — the implementer cannot settle a question → it comments the question, labels the issue `needs-clarification`, finishes the entry as failed with the reason "clarification", and dependents show blocked; the Inbox gains a row (UC-VIBE-05).
X3: S3 — tests or the document check fail and cannot be fixed → the entry shows failed with the reason and the last command's output; a notification is sent; the run goes on to the next entry that does not depend on it.
X4: T1 — the app was quit or the machine slept during a run → on the next opening the state shows "interrupted"; nothing restarts; the banner offers Inspect worktrees, then Resume (`vio issues resume`) (PAT-9).
X5: T1 — the prototype is frozen → Play is not offered (UXR-VIBE-002).
X6: S2 — the runner session waits at a permission prompt → the dock tab turns amber and flashes; the person answers in the terminal; the app never sends keystrokes to a permission prompt.
O1: Each finished issue is closed with commits carrying `Issue:`, `Docs:` and `Spec-Ref:` trailers and a patch release of the documents; the run state is kept in the project's run file.
K1: The floors stand in for approval: tests pass, documents check clean with no drafts, commits made, a bug cites the requirement it violated (UXR-VIBE-003).
W1: `vio run play` (or `vio run play --allow-red`), then repeat `vio run next`; for each issue hand it to a fresh `prototype-implementer` agent (the `vibe-run` skill); `vio run pause`, `vio run stop`, `vio run status`; `vio issues resume` after an interruption.
