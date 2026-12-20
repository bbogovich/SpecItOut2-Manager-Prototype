---
id: F-SET-4
title: Roles, identities and the organization's people
status: active
version: 0.2.0
rev: 0
page: FEAT.SET
slot: features
order: 4
source: [SRC-2#UC-SET-06, SRC-2#UC-SET-12, SRC-2#UC-SET-13, SRC-2#UC-SET-14]
requires: [F-SUITE-1]
hash: cf55167daefa
---

G1: A person says who holds which role in each project by handle, while real identities stay private.
C1: A project's roles are listed with the handles that hold them, read from and written to the project's `sdd.json`.
C2: A person's real name, email and token reference are kept only in the private organization metadata, and documents cite people by alias.
C3: A role change is shown as the exact change to `sdd.json` before it is written and is recorded with the acting person.
C4: The roles a person may act as are exactly those the person holds in the project.
C5: A project's documentation-site audience (public, internal, public-site) is set per project and publishing refuses to make a private repository public.
C6: Later: handles are mapped to signing keys, and a role or signer change needs a signed approval from an existing holder of the Architect or Product Owner role.
AC1: Every role of a project is listed with its handles, and a handle can be added or removed (UC-1).
AC2: No repository file contains a real name, email address or token of a person; only aliases (UC-2).
AC3: Before a role change is written, the change to `sdd.json` is shown; declining writes nothing (UC-1).
AC4: The acting-as choice offers only the roles that the signed-in alias holds in the project (UC-1).
AC5: Publishing a documentation site for a private repository as public is refused with a reason (UC-3).
AC6: Later: a role change without a signed approval from an existing Architect or Product Owner is refused (UC-4).
A1: F-SUITE-1
N1: The plugins have no `sio roles` command yet; the app edits the `roles` of `sdd.json` itself, as a commit (UXQ-1).
