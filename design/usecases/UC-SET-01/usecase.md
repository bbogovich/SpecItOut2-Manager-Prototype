---
id: UC-SET-01
title: "First launch: check prerequisites and configure"
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SET
persona: [PER-ADM]
serves: [F-SET-1]
realizes: [F-SET-1.UC-1]
satisfies: [F-SET-1.AC1, F-SET-1.AC2, F-SET-1.AC3, F-SET-1.AC4, F-SET-1.AC5]
screens: [SCR-SET-01, DLG-CMN-04]
flow: FL-SET-01
source: [SRC-2#UC-SET-01]
hash: 76049c444006
pins: [definition@0.2.0]
---

G1: Confirm that git, the agent CLI, python, the plugins, the plugin clients and the vault are present and correct, and fix what is missing, in one sitting.
P1: SpecItOut starts on this machine for the first time, or the person chooses Setup checklist from the Help menu.
T1: The app opens the Welcome and setup checklist window instead of a workspace (SCR-SET-01).
S1: The window lists every prerequisite as a row with its state, the version found and why it is needed; checks run while it is open (SCR-SET-01).
S2: The person reads the first row that is not ok; its Fix button shows the exact command or settings change (SCR-SET-01).
S3: The person clicks Fix; a confirmation shows the command and where it runs, and the person clicks Run (SCR-SET-01).
S4: The command output streams in the row's detail; when it ends the row is checked again and turns ok (SCR-SET-01).
S5: The person repeats S2 to S4 for each remaining row, or leaves rows they do not need yet (SCR-SET-01).
S6: When no required row is open the person clicks Continue; the app goes on to the workspace step (FL-SET-01, SCR-SET-02).
X1: S1 — the vault is missing or unreachable → the row says which vault functions are unavailable; Continue stays enabled.
X2: S3 — the command fails → the failing command and its output are shown with Retry and Show log (DLG-CMN-04, PAT-5).
X3: S2 — the agent CLI or a plugin needs an installation the app cannot do itself (an account sign-in) → the row shows the steps for the person and a Check again button.
X4: S1 — a plugin is enabled at user level → the row is flagged with the settings change that removes it and enables the plugin only in the projects that need it (UC-SET-09).
O1: Every required prerequisite is ok, or the person has seen what is unavailable and why; nothing was installed or changed without a Run click.
K1: There is no gate; the person's click on Run is the consent for each command.
W1: `claude --version`, `git --version`, `python3 --version`, `sio --version`, `sio env` and `sio-vault stats` show each state; plugins are installed with `claude plugin install sio-vault@specitout-plugins` and enabled per project in `.claude/settings.json`.
