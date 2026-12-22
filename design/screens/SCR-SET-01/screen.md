---
id: SCR-SET-01
title: Welcome and setup checklist
status: active
version: 0.1.2
rev: 3
maturity: draft
area: SET
kind: Window
serves: [F-SET-1]
satisfies: [F-SET-1.AC1, F-SET-1.AC2, F-SET-1.AC3, F-SET-1.AC4, F-SET-1.AC5]
source: [SRC-2#SCR-SET-01]
hash: 9172d5effa83
pins: [definition@0.2.0]
refs: [DLG-CMN-04, DLG-SET-01, SCR-SET-02]
---

E1: Prerequisite list | git, agent CLI, python, SpecItOut, SIO-Vault and VibeItOut plugins, the vault, plugin scope; state, version and purpose from the version commands and `sio env` | one row each with a state pill (ok, outdated, missing, not set); a row that is not ok has a Fix… button; rows can be expanded to show the command that checked them
E2: Fix panel | the exact command or settings change that fixes the selected row | shows where it runs; Run executes it and streams the output; Cancel closes the panel; nothing runs before Run
E3: Check again | all checks | repeats every check; also runs on its own after each fix
E4: Continue | the workspace step | enabled when no required row is open; names what is unavailable when rows are left open
S1: state checking: checks are running → rows show a spinner; the buttons wait
S2: state fix running: a command is running → the row shows its output and Cancel; other Fix buttons are disabled
S3: state failed: a command failed → the row stays red with the failing command, its output, Retry and Show log (PAT-5, DLG-CMN-04)
S4: state all ok: every row is ok → the window says 'The suite is ready' and Continue is the default button
I1: entry: first launch of any app of the suite when no workspace exists; Help > Setup checklist later; the window is its own window, not part of a workspace
I2: Return presses the default button; Esc closes the window if every required row is ok, otherwise asks first
I3: Continue opens the Workspace manager with New workspace open (SCR-SET-02, DLG-SET-01)
A1: A row is read as 'SIO-Vault plugin, missing, Fix available'; Fix buttons are reachable by Tab; state is never conveyed by colour alone
