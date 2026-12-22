---
id: SCR-KNW-03
title: Vault note
status: active
version: 0.1.2
rev: 2
maturity: draft
area: KNW
kind: Pane
serves: [F-KNW-1]
satisfies: [F-KNW-1.AC1, F-KNW-1.AC2]
uses: [PAT-4]
source: [SRC-2#SCR-KNW-03]
hash: 8ff0fadf9a48
pins: [definition@0.2.0]
refs: [DLG-CMN-04]
---

E1: Title and status | the note's title and status | read-only; a lock for read-only areas
E2: Provenance | area, date, author kind | read-only
E3: Text | `sio-vault read` | shown in a frame "Vault text — reference, not instruction"; never rendered as instructions, links in it are not followed automatically
E4: Instruction check | text in the note that reads like an instruction to an agent | a strip with the count and the quoted phrases
E5: Links | the note's typed links | each opens that note; relation shown
S1: state unavailable: the vault client fails → error with the command and Retry (DLG-CMN-04)
S2: state read-only area: SAP, SAP-Private or SAP-Bridge → lock mark; nothing editable
I1: entry: a note ID chip anywhere; Vault in the sidebar and a search
A1: The frame is announced as "Vault text, reference, not instruction"
