---
id: F-GEN-2
title: Native, quiet and accessible
status: active
version: 0.2.0
rev: 0
page: FEAT.GEN
slot: features
order: 2
source: [SRC-2#UXR-GEN-009, SRC-2#UXR-GEN-013, SRC-2#accessibility]
requires: []
hash: 0b0f17b7a58f
---

G1: Every person, whatever their role or ability, can use every app of the suite without friction, and the apps do not interrupt them without cause.
C1: The apps behave like Mac applications: standard controls, menus, shortcuts, light and dark appearance, system text size.
C2: Everything a pointer does has a keyboard path, including every decision on a gate.
C3: Every identifier, status and indicator has a text equivalent for assistive technology, and no meaning is carried by colour alone.
C4: Each screen offers one primary action; actions the acting role cannot take are not offered, while the information stays readable by every role.
C5: The apps interrupt only for something that waits on a person, and each kind of interruption can be switched off.
AC1: Every action available with a pointer is available from the keyboard, and a gate can be decided without a pointer (UC-1).
AC2: Every ID chip, status pill and indicator dot is read by assistive technology as its kind, value and state (UC-1).
AC3: No state is distinguished by colour alone; each has a text or shape cue (UC-1).
AC4: Text and controls meet WCAG 2.2 AA contrast in light and dark appearance, follow the system text size and respect reduced motion (UC-1).
AC5: A person acting in a role sees no control for an action that role cannot take, and still reads everything the role does not own (UC-1).
AC6: Each kind of notification and sound can be switched off, and the system's do-not-disturb is respected (UC-1).
N1: Accessibility is a baseline, not a later pass; the checklist is UXR-GEN-018.
