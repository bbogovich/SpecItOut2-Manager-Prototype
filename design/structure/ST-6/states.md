---
id: ST-6
title: Agent session
status: active
version: 0.1.0
rev: 0
maturity: draft
serves: [F-SUITE-3]
source: [SRC-9#activity, SRC-8#terminals]
applies_to: [SCR-SESS-01, SCR-SESS-02]
hash: 475ce609c650
pins: [definition@0.2.0]
---

S1: state trust pending: the folder-trust prompt is open in the terminal; the app waits for the person
S2: state starting: the agent CLI is launching in the project folder
S3: state working: a prompt or tool call is running (hooks: prompt submitted, tool use)
S4: state waiting for you: the agent asks for permission or input (hooks: notification of a permission prompt or question)
S5: state idle: the agent finished its turn (hooks: stop)
S6: state failed: the process ended with an error, or a stall passed ten minutes without output
S7: state ended: the process ended normally
T1: S1 → S2 — the person answered the trust prompt in the terminal
T2: S2 → S3 → S5 — normal work
T3: S3 → S4 → S3 — the person answers in the terminal
T4: any → S6, S7 — the process ends
V1: Hooks are the source of the state; reading the terminal output is only a fallback and is shown as estimated.
V2: Dots: working green, waiting for you amber and flashing, idle gray, failed red, ended none.
