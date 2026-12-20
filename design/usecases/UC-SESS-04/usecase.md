---
id: UC-SESS-04
title: Attach to a session from another app
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SESS
persona: [PER-DEV, PER-SOLO]
serves: [F-SESS-1]
realizes: [F-SESS-1.UC-1]
satisfies: [F-SESS-1.AC1, F-SESS-1.AC2]
screens: [SCR-SESS-02, SCR-SESS-01]
source: [SRC-2#UXD-3]
hash: e85aed19a87d
pins: [definition@0.2.0]
---

G1: Open, in the app I am in, a session another app started, and find it as I left it.
P1: A session runs, started from another app of the suite (for example BuildItOut), or by this app earlier.
T1: The person selects the session in the Agents section, or Show in Agents (SCR-SESS-02), or follows a deep link from an inbox row.
S1: The Agents section lists the session with its app of origin (SCR-SESS-02).
S2: The person clicks Show; this app's dock opens a tab attached to the same session, with its scrollback (SCR-SESS-01).
S3: The person works with the session; the other app, if open, still shows it.
X1: S2 — the session's host process is a different app → the dock attaches to the session through the core; a banner says "Hosted by BuildItOut" and the session continues if that app quits (UXQ-2).
X2: S2 — the session ended meanwhile → the tab opens as a read-only transcript with its result (UC-SESS-06).
X3: S2 — two apps show the same session → input is accepted from the app that has focus; the other shows it read-only until focused.
O1: Nothing is recorded; no new session is created.
K1: None.
W1: Open the same terminal session, or `claude --resume <session id>` in the project folder.
