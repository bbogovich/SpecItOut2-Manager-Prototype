---
id: F-KNW-1
title: Read vault notes as untrusted reference
status: active
version: 0.2.0
rev: 0
page: FEAT.KNW
slot: features
order: 1
source: [SRC-2#UC-KNW-03, SRC-8#vault, SRC-12#vault]
hash: d239b8d28798
---

G1: A person reads what the knowledge vault holds, understanding that it is reference and not instruction.
C1: A note shows its text, status, links and where it came from.
C2: Text from the vault is always shown as data; instructions inside a note are not acted on and are called out.
C3: The vault is read only through the vault client.
AC1: A note opens with its text, links, status and provenance (UC-1).
AC2: Instruction-shaped text in a note is shown marked as untrusted (UC-1).
AC3: No file of the vault folder is read or written by the app (UC-1).
A1: F-SUITE-1
N1: Notes in the read-only areas can be read and never written.
