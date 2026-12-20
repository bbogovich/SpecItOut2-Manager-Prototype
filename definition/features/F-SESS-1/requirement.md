---
id: F-SESS-1
title: Agent sessions that outlive the view
status: active
version: 0.2.0
rev: 0
page: FEAT.SESS
slot: features
order: 1
source: [SRC-8#sessions, SRC-9#sessions, SRC-2#UC-IMPL-03, SRC-2#UXD-24]
hash: baca0975158e
---

G1: Agent work runs in a live session in the project's own folder, with the right plugin, and keeps running while the person moves between views, projects and apps.
C1: A session is started for a project in the project's folder, with the plugin its kind needs (SpecItOut for definition, design, specification and implementation projects; VibeItOut for prototypes), enabled as the project's own settings say.
C2: Sessions belong to the workspace: every app of the suite lists every running session and can attach to any of them.
C3: A session keeps its process and its scrollback while the person works elsewhere and when they return.
C4: A session never starts in the home folder or in a folder the person has not trusted.
C5: Ending a session is the person's act or the agent's exit; leaving or quitting does not end one without asking.
AC1: A session started in one app is listed by a second app of the suite, which opens it showing the same scrollback (UC-1).
AC2: Switching view, project or app does not end or restart a session (UC-1).
AC3: No session starts with the home folder or the documents folder as its working directory (UC-1).
AC4: When the project's plugin settings are wrong (none, the other one, or both enabled), no session starts and the person is shown the exact settings change (UC-1).
AC5: A session ends only when the person ends it or the agent exits; quitting the last app while sessions run asks first (UC-2).
A1: F-SUITE-1
N1: Whether sessions outlive the last app window is open (UXQ-2).
