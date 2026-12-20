---
id: UC-SESS-01
title: Start an agent session on an item
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SESS
persona: [PER-DEV, PER-SOLO, PER-PROTO]
actors: [implementer agent, reviewer agent]
serves: [F-SESS-1, F-SESS-4]
realizes: [F-SESS-1.UC-1, F-SESS-4.UC-1]
satisfies: [F-SESS-1.AC3, F-SESS-1.AC4, F-SESS-4.AC1, F-SESS-4.AC2, F-SESS-4.AC3]
screens: [DLG-SESS-01, SCR-SESS-01, DLG-CMN-04]
flow: FL-SESS-01
source: [SRC-2#UC-IMPL-03, SRC-8#hand-off, SRC-9#sessions]
hash: 7116b69b5647
pins: [definition@0.2.0]
---

G1: Start the right agent on an item, in the project's folder with the right plugin, and see it begin, without typing into the terminal.
P1: A project is open; the item is one the person may work on (for example an issue at ready, or a prototype issue).
T1: The person chooses Start agent… on an item in any app (⇧⌘R), or Start session on a project in the sidebar.
S1: The start sheet opens with the item, the skill or agent the item's stage calls for, the project folder, the permission mode, the model and the folder's trust status (DLG-SESS-01).
S2: The person reads the proposed prompt with Review prompt, changes the skill, mode or model if needed and clicks Start.
S3: The app checks the project's plugin settings; they are right, so it goes on.
S4: The app checks that the folder is trusted; it is, so it writes the prompt file and starts `claude` in the project folder.
S5: The agent dock shows the new tab; the session reports working through its hooks (SCR-SESS-01).
S6: The app tells the session to read the prompt file; the agent begins the stage's skill on the item.
X1: S3 — the project has no plugin, the other plugin or both enabled → the sheet shows the exact change to the project's settings and does not start; nothing runs (DLG-CMN-04).
X2: S4 — the folder is not trusted by Claude → the session starts and shows "Waiting for you in the terminal: answer the trust question"; no prompt is sent until the person has answered it in the terminal.
X3: S4 — the working directory would be the home folder → the sheet refuses and offers the project folder.
X4: S5 — `claude` cannot be started → the sheet stays open with the command, its error text and Retry (DLG-CMN-04).
O1: A session exists in the workspace, in the project's folder; the prompt file is kept at `<project>/.specitout/prompts/` or the app's folder; the task is recorded for the session.
K1: None. Starting an agent is not a gate; whatever the agent proposes is still decided by a person (UXR-GEN-003).
W1: `cd <project>` then `claude` (plugin enabled in the project's `.claude/settings.json`), then ask for the stage's skill, for example "Use the implement skill on #41".
W2: `sio-delegate run <function> --prompt-file prompt.md --issue 41 --background` for an unattended run; `sio-delegate status <id>`.
