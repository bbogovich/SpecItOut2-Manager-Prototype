---
id: F-SUITE-6
title: Windows and Linux equivalents on a shared core
status: active
version: 0.2.0
rev: 0
page: FEAT.SUITE
slot: features
order: 6
source: [SRC-1, SRC-3#s11]
requires: [F-SUITE-1]
hash: 9e87a9ab17fd
---

G1: Participants on Windows and Linux use the same suite with the same behaviour as on the Mac.
C1: Each app of the suite exists for macOS first and later for Windows and Linux, with the same views, decisions and agent sessions.
C2: Behaviour that does not depend on the platform — reading projects, calling the plugins, deriving status, anchoring annotations, tracking agents — is the same code on every platform.
C3: Each platform's apps follow that platform's conventions for menus, shortcuts, windows and notifications.
AC1: The same workspace opened on macOS and Linux lists the same projects, decisions and derived states (UC-1).
AC2: A defect in derived status fixed once is fixed on every platform (UC-1).
N1: The platform and the shared core are chosen in the specification (ADR-1, ADR-2).
