---
id: F-SET-5
title: Agent hosts, models, preferences and process policy
status: active
version: 0.2.0
rev: 0
page: FEAT.SET
slot: features
order: 5
source: [SRC-2#UC-SET-07, SRC-2#UC-SET-08, SRC-2#UC-SET-11, SRC-2#UC-SET-15, SRC-3]
requires: [F-SUITE-1]
hash: 38816836d7e7
---

G1: A person chooses how agents run and what they cost, and the choices apply to every app of the suite.
C1: The agent CLI is chosen per project, the model per agent and task, and delegated functions are shown with the model that runs them.
C2: Agent sessions start only in the folder the work is about, never in the person's home folder, and never type into a trust or permission prompt.
C3: Preferences (appearance, notifications, terminal, default view per role, sitting reminders) are kept once per person and apply in every app.
C4: The review policy per gate (required or automatic) and the express lanes are set per workspace, product and change type, with the client's warnings shown.
C5: Prices in USD per million tokens are entered per model so cost views can show money as well as tokens.
AC1: A session is started in the project folder; if none applies, in `~/.specitout`; never in the home folder or in `~/Documents` itself (UC-1).
AC2: When the folder is not yet trusted by the agent CLI, the person sees that the agent is waiting for them to answer in the terminal, and no prompt text is sent until they have (UC-1).
AC3: The model of each agent and task, and which functions are delegated, are visible, and a change is made through `sio config` and `sio-delegate` (UC-1).
AC4: A preference changed in one app takes effect in every other running app of the suite (UC-2).
AC5: A gate set to automatic shows the client's warning for that gate before the setting is saved (UC-3).
AC6: A cost view shows money only for models that have a price, and tokens for all (UC-4).
A1: F-SUITE-1
N1: Pricing, models and delegation live in `~/.claude/specitout.json` and are read and written only through `sio config` (UXQ-1).
