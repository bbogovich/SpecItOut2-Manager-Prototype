---
id: F-SUITE-5
title: The apps hold no process state
status: active
version: 0.2.0
rev: 0
page: FEAT.SUITE
slot: features
order: 5
source: [SRC-2#concept, SRC-3#s10, SRC-5#s25]
requires: [F-SUITE-2]
hash: 0d5fb5f7a3cc
---

G1: Everything the apps show comes from the projects, and everything they change goes through the plugins, so the apps never disagree with an agent session or the terminal.
C1: Issues, queues, documents, decisions and the vault are read and written only through the plugins' clients, under the same rules as an agent session.
C2: The apps keep locally only workspaces, window layout, preferences, unfiled annotations and re-entry notes.
C3: Every action in an app can also be done from an agent session or a terminal, and the apps show how.
C4: A change made outside the apps — by an agent, a terminal or another person through the forge — is shown without restarting.
AC1: Removing an app's local data loses no issue, decision, document change or vault note (UC-1).
AC2: An issue labelled by an agent session in a terminal shows its new label in every app within five seconds (UC-1).
AC3: Every write an app makes appears in the project's history attributed to the person, with the acting role (UC-1).
