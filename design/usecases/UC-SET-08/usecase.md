---
id: UC-SET-08
title: Set preferences
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SET
persona: [all]
serves: [F-SET-5]
realizes: [F-SET-5.UC-2]
satisfies: [F-SET-5.AC4]
screens: [SCR-SET-03]
source: [SRC-2#UC-SET-08]
hash: 392fe8630902
pins: [definition@0.2.0]
---

G1: Make the suite look, notify and behave as the person likes, once for every app.
P1: Any app of the suite is running.
T1: The person presses ⌘, (SCR-SET-03).
S1: Settings opens on General: appearance (system, light, dark), default view per role, sitting reminder interval, and what Acting as starts with (SCR-SET-03).
S2: On Notifications the person chooses which events notify: decisions waiting, agent question, run failed, suspect on my item; and quiet hours (SCR-SET-03).
S3: On Terminal the person chooses the font, size, colors and the shell for plain terminal tabs (SCR-SET-03).
S4: Every change applies at once; there is no Apply button for these tabs (SCR-SET-03).
X1: S4 — macOS notification permission is not granted → the tab shows a banner with Open System Settings; the choices are kept.
X2: S1 — another app of the suite is running → it adopts the change within five seconds.
O1: The preferences are stored once per person; every app of the suite uses them.
W1: There is none; preferences belong to the apps.
