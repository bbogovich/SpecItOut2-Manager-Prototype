---
id: F-INIT-1
title: Initialize a product and its tiers
status: active
version: 0.2.0
rev: 0
page: FEAT.INIT
slot: features
order: 1
source: [SRC-2#UC-INIT-01, SRC-2#UC-INIT-03, SRC-2#UC-INIT-04, SRC-2#UC-INIT-05]
requires: [F-SUITE-1, F-SET-2]
hash: 70d2abd50be3
---

G1: A person starts a new product with its definition, design, specification and implementation placed correctly, after seeing exactly what will be created.
C1: A new product is initialized from a name and a layout: federated (a repository per tier), consolidated (one repository) or standalone (one tier on its own), with the design tier chosen yes, no or automatic.
C2: Before anything is written, the suite shows the plan: every file, branch, queue and manifest that initialization would create, and every warning.
C3: Initialization is applied only after a person confirms the plan; the confirmation is a gate decision recorded with the person's alias.
C4: When initialization succeeds the new projects join the open workspace; when it fails the person is told what exists and what does not.
C5: After initialization the person is asked about a forge: create a repository, connect an existing one, or stay local.
C6: V2: a domain project can be created and components, consumers and product variants registered in it.
AC1: No file or branch exists in the target folder until the person has confirmed a plan that listed it (UC-1).
AC2: The plan lists every file and branch to be created, each with the repository it belongs to, and every warning the client raised (UC-1).
AC3: Choosing federated, consolidated or standalone changes the plan to the matching set of repositories (UC-1).
AC4: The confirmation is recorded with the confirming alias and the time (UC-2).
AC5: After a successful apply, every new project is in the workspace and carries the plugin its kind requires (UC-1).
AC6: After a failed apply, the report names the step that failed and lists what was created (UC-1).
AC7: V2: a domain lists the components it registers, with their codes and consumers by alias (UC-3).
A1: F-SET-2
N1: The client is `sio init --name N --layout federated|consolidated|standalone|custom --dir D [--design auto|yes|no] [--forge] [--apply]`; without `--apply` it is a dry run.
