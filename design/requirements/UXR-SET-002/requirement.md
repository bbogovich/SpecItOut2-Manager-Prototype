---
id: UXR-SET-002
title: Agent sessions never start in the home folder
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SET
serves: [F-SET-5]
applies_to: [SCR-SET-03, SCR-SET-01]
source: [SRC-8#trust, SRC-9#activity]
hash: c162c8b4f208
pins: [definition@0.2.0]
---

C1: The app MUST start an agent session in the folder the work is about (the project or repository); otherwise in `~/.specitout`; otherwise in `/tmp`. It MUST NOT start one in `$HOME` or in `~/Documents` itself.
C2: Before it sends any prompt to a session, the app MUST check that the working directory or a folder above it has `hasTrustDialogAccepted` in `~/.claude.json` (read only). If not, it MUST show that the agent is waiting for the person to answer in the terminal, and hold the prompt until they have.
C3: The app MUST NOT type into a trust or permission prompt; permission prompts stay visible in the terminal pane for the person to answer.
V1: Start a session in a never-trusted project folder; the app shows 'waiting for you' and sends nothing until the trust prompt is answered by hand.
V2: Start a session with no project open; the process's working directory is `~/.specitout`.
