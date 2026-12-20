---
id: F-SET-2
title: Workspaces and the projects in them
status: active
version: 0.2.0
rev: 0
page: FEAT.SET
slot: features
order: 2
source: [SRC-2#UC-SET-02, SRC-2#UC-SET-03, SRC-2#UC-SET-04, SRC-2#UC-SET-09, SRC-2#UC-SET-10]
requires: [F-SUITE-1]
hash: 279d20f9c3ce
---

G1: A person groups the projects they work on into workspaces on this machine, and every app of the suite shows the same workspaces and projects.
C1: A workspace is a named, local group of project folders, SpecItOut projects and VibeItOut prototypes together; it is per person and is not shared or governed.
C2: Adding projects scans a folder for repositories that contain `.specitout/sdd.json` and lists each with its name, kind, tiers and pin.
C3: A project's kind tells a SpecItOut project (definition, design, specification, implementation, or several) from a VibeItOut prototype.
C4: A project is flagged when the plugin its kind requires is not enabled for it, when both plugins are enabled, or when a plugin is enabled at user level.
C5: Enabling the required plugin for a project shows the exact settings change and applies it only with the person's agreement; it takes effect in a new agent session.
C6: Removing a project or closing a workspace changes only the local list; the repository, its branches and its issues are not touched.
C7: Switching between workspaces and projects keeps each one's place.
AC1: A workspace created in any app is listed with the same projects in every other app of the suite (UC-1).
AC2: Scanning a folder lists every repository with `.specitout/sdd.json` below it, with its kind, and marks those already in the workspace (UC-1).
AC3: A project whose `kind` is `prototype` is shown as a prototype and any other kind as a SpecItOut project (UC-1).
AC4: A project that has `.specitout/sdd.json` but lacks its plugin, has both plugins enabled, or has a plugin enabled at user level is flagged, and the flag names the settings change that fixes it (UC-2).
AC5: Before a project's `.claude/settings.json` is changed, the person sees the exact change; declining leaves the file untouched (UC-2).
AC6: After a project is removed from a workspace, its repository is byte-for-byte unchanged (UC-3).
AC7: After switching to another workspace and back, the project and place last used are restored (UC-4).
A1: F-SUITE-1
N1: The rule is: kind `prototype` requires the VibeItOut plugin, any other kind requires the SpecItOut plugin; a project has exactly one of them (the person's global instructions).
N2: The plugins have no `sio workspace scan` command yet; the app scans folders itself and reads `sdd.json` (UXQ-1).
