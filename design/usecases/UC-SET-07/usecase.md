---
id: UC-SET-07
title: Configure agent hosts, models and delegation
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SET
persona: [PER-ADM]
serves: [F-SET-5]
realizes: [F-SET-5.UC-1]
satisfies: [F-SET-5.AC1, F-SET-5.AC2, F-SET-5.AC3]
screens: [SCR-SET-03]
source: [SRC-2#UC-SET-07]
hash: 8ea4ec003e3e
pins: [definition@0.2.0]
---

G1: Choose the agent CLI per project, the model per agent and task, and which functions are delegated, and be sure sessions start only where it is safe.
P1: The agent CLI is installed (UC-SET-01).
T1: The person opens Settings > Agents and models (⌘, ) (SCR-SET-03).
S1: The tab lists the agent CLIs found (Claude Code, Qwen Code, OpenCode) with the version, and the default host for each project (SCR-SET-03).
S2: The person chooses a host for a project; the tab shows the folder in which its sessions will start (the project's folder) and whether the CLI has accepted it as trusted (SCR-SET-03).
S3: The agents table lists each agent with its model; the person changes a model from the list of models the host offers (SCR-SET-03).
S4: The delegation table lists the functions that run in their own session and the model each uses; the person turns a function on or off (SCR-SET-03).
S5: The person clicks Apply; the changes are written through the clients (SCR-SET-03).
X1: S2 — the folder is not trusted yet → the row says the agent is waiting for the person to answer in the terminal, and the app sends no prompt until it is answered (UXR-SET-002).
X2: S2 — no project folder applies (no project is open) → sessions start in `~/.specitout`; never in the home folder (UXR-SET-002).
X3: S5 — a model is not offered by the host → the row is flagged and Apply names it.
O1: Each project and agent has a host and a model; delegated functions are listed; sessions start in the project folder.
W1: `sio config show`, `sio config set models.<agent> <model>`, `sio-delegate list`, `sio-delegate model <function> <model>`.
