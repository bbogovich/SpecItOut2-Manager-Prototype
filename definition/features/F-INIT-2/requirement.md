---
id: F-INIT-2
title: Initialize an implementation project and set its pins
status: active
version: 0.2.0
rev: 0
page: FEAT.INIT
slot: features
order: 2
source: [SRC-2#UC-INIT-02, SRC-2#UC-INIT-06]
requires: [F-INIT-1]
hash: f47b193efa3c
---

G1: A developer starts an implementation project from a fitting template and ties it to the specification version it builds against.
C1: An implementation project is described by kind (app, library, cli, service, other), language, platforms, framework, targets and dependencies.
C2: Templates matching the description are listed with the reason each matches; the person picks one or none.
C3: The implementation profiles (impl-*) that apply are laid down with the template.
C4: Each tier has a pin: the version of the tier above that it builds against; setting or moving a pin shows what changes before it is written.
C5: Moving a pin makes items that cite older text suspect, and the suite shows how many.
AC1: Describing a kind, language and platform lists the matching templates, each with the reason it matches, or says that none match (UC-1).
AC2: The dry run shows the files the template and profiles will add before anything is written (UC-1).
AC3: A project's pin to its upstream version is shown in the project's settings (UC-2).
AC4: Before a pin is moved, the suite shows the old and new version and the count of items that become suspect (UC-2).
AC5: A pin is written only after the person agrees, and the move is recorded with the person's alias (UC-2).
A1: F-INIT-1
N1: The clients are `sio templates match --kind K [--platform P] [--framework F] [--language L]` and `sio init … --impl-kind … --template …`; pins are changed by `sio-docs repin` (UXQ-1 notes there is no `sio pin set`).
