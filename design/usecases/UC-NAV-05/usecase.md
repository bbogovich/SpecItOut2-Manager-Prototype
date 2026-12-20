---
id: UC-NAV-05
title: Start or end a sitting with a re-entry note
status: active
version: 0.1.0
rev: 0
maturity: draft
area: NAV
persona: [PER-SOLO]
actors: [agent]
serves: [F-NAV-3]
realizes: [F-NAV-3.UC-1, F-NAV-3.UC-2]
satisfies: [F-NAV-3.AC1, F-NAV-3.AC2, F-NAV-3.AC3, F-NAV-3.AC4]
screens: [DLG-SHELL-04]
source: [SRC-2#UC-NAV-05, SRC-2#UXD-25]
hash: 0f0668c62014
pins: [definition@0.2.0]
---

G1: Open where the last sitting ended, and leave a note of where things stand, what is next and what is unclear.
P1: A workspace was used before, or the person is ending the current sitting.
T1: Opening a workspace starts a sitting; ending one is Session ▸ End Sitting (⇧⌘E), or closing the last window of the workspace.
S1: On opening, the window restores the last view and selection of each project and the Re-entry note sheet shows the last note: where things stood, what was next, open questions (DLG-SHELL-04).
S2: The person dismisses the note with Return, or edits it to keep it current.
S3: On ending, the sheet opens with an empty note and the buttons "Draft with agent" and "Save".
S4: "Draft with agent" starts a short session that reads the day's activity and proposes a note, shown in the sheet for editing (SCR-SESS-01).
S5: The person edits the note and chooses Save.
X1: S1 — no earlier note → the window opens at the Inbox without a sheet.
X2: S4 — the agent session fails or the project is not trusted → the sheet keeps the person's text and shows why (DLG-CMN-04).
X3: S3 — agents are still working → the sheet lists them and offers to leave them running (they keep their sessions, UXQ-2).
O1: The note is captured in the project's knowledge with the date and the person's alias; it is shown at the next sitting in any app.
K1: A drafted note is kept only after the person saves it.
W1: `sio-vault capture …` and `sio-vault context` at the start of a session.
