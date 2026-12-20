---
id: F-DEL-2
title: Assemble, check and decide a release
status: active
version: 0.2.0
rev: 0
page: FEAT.DEL
slot: features
order: 2
source: [SRC-2#UC-DEL-01, SRC-2#UC-DEL-02, SRC-2#UC-DEL-03, SRC-2#UC-DEL-06, SRC-2#UC-DEL-07]
requires: [F-DEL-1]
hash: aca72ac922e5
---

G1: The product owner assembles accepted work into a release candidate, sees what blocks it, reads the notes and decides go or no-go; a go is recorded and tagged.
C1: A release candidate collects the accepted work items and the fixes made since the last release.
C2: A readiness report states what is accepted, what blocks, and whether every review is approved or waived.
C3: An agent drafts the release notes; the owner reads and edits them.
C4: A go is recorded as a release with its notes, the person who decided it and the version tag; a no-go records nothing and the candidate stays open.
C5: A release record is permanent; a mistake in it is corrected in the next release's notes.
C6: After a go the owner sees the tag and the steps that distribute the release (Later).
AC1: The report lists every blocker with the item it concerns (UC-1).
AC2: A go is available only when the check reports no blocker or the owner has recorded an override with a reason (UC-2).
AC3: A recorded release has a record in the release history, a tag and the deciding person (UC-2).
AC4: A no-go leaves the release history unchanged (UC-2).
AC5: A release record cannot be edited or deleted (UC-2).
N1: The plugins have sio release check and sio release record with --notes-file, --go-by and --tag; a recorded no-go needs a client command not yet in the plugins (UXQ-1).
