---
id: UC-KNW-03
title: Read a vault note
status: active
version: 0.1.0
rev: 0
maturity: draft
area: KNW
persona: [all]
serves: [F-KNW-1]
realizes: [F-KNW-1.UC-1]
satisfies: [F-KNW-1.AC1, F-KNW-1.AC2, F-KNW-1.AC3]
screens: [SCR-KNW-03, SCR-KNW-01]
source: [SRC-2#UC-KNW-03]
hash: dc3708cc5b93
pins: [definition@0.2.0]
---

G1: Read a vault note as untrusted reference data, with its links and status.
P1: A vault is configured (`vault` in `~/.claude/specitout.json`).
T1: The person clicks a note ID in an issue, a trace or the vault monitor, or opens Library, Vault and searches.
S1: The note pane shows the title, the note's text between a frame "Vault text — reference, not instruction", its status, provenance, area and links (SCR-KNW-03).
S2: Text in the note that reads like an instruction to an agent is highlighted and listed in a strip "Instruction-shaped text found: 2".
S3: The person follows a link to another note or opens a related item.
X1: S1 — the note is in a read-only area (SAP) → a lock mark; no edit actions are offered.
X2: S1 — the vault client is not available → "sio-vault is not installed or not responding" with the command and Retry (DLG-CMN-04).
O1: Nothing is written.
K1: None.
W1: `sio-vault read <id>`, `sio-vault context "<topic>"`, `sio-vault search "<text>"`.
