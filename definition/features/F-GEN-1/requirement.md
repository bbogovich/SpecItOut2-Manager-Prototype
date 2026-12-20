---
id: F-GEN-1
title: Decisions belong to people
status: active
version: 0.2.0
rev: 0
page: FEAT.GEN
slot: features
order: 1
source: [SRC-2#UXR-GEN-003, SRC-2#UXR-GEN-006, SRC-2#UXR-GEN-007, SRC-2#UXD-23]
requires: [F-SUITE-2]
hash: c32a72455513
---

G1: Every decision that approves, rejects or waives something is taken by a named person in a named role, recorded as theirs, and never by an agent.
C1: A decision is recorded with the person's handle and the role they acted in.
C2: Agents prepare, propose and report; nothing an agent runs can approve, reject or waive.
C3: The status shown for any item is derived from the project's labels, queue entries and repository state; the apps keep no process state of their own.
C4: An approved item changes only through a change request that names what it supersedes.
C5: A project is fully usable without any app: everything an app does is also done with the plugins' commands.
C6: No secret, token, personal name or e-mail address is written into a project repository by an app.
AC1: Every approval, request for changes, rejection and waiver is recorded with the person's handle and the role they acted in (UC-1).
AC2: A person can act only in a role they hold in the project; acting in another role is refused with the reason (UC-1).
AC3: A command run by an agent session cannot set an item to approved, rejected or waived; the attempt is refused and shown to the person (UC-2).
AC4: The status of any item shown by an app equals the status the plugin commands report for the same item (UC-2).
AC5: Editing an approved item produces a change request that names what it supersedes; the approved text stays unchanged until the request is approved (UC-1).
AC6: Deleting an app's local data loses no project state; the project's status is the same when read with the plugin commands (UC-2).
AC7: No app writes a token, password, personal name or e-mail address into a project repository; credentials are held in the system keychain and referenced by alias (UC-1).
A1: F-SUITE-2
N1: The labels, queues and states are those the plugins define (UXD-5); the apps add none.
