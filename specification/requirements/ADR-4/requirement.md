---
id: ADR-4
title: Deep links by URL scheme
status: active
version: 0.2.0
rev: 0
page: ARCH
slot: decisions
order: 4
realizes: [F-SUITE-4]
hash: 20311eb8a28d
---

C1: Each app SHALL register its own URL scheme (specitout, builditout, vibeitout, mockitout, architout) with the platform, with open?workspace=&project=&id= links.
C2: An app SHALL pass a link it does not own to the owning app, or to SpecItOut's read-only view when that app is missing.
V1: A link to each item kind opens the owning app on that item.
