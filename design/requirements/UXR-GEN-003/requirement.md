---
id: UXR-GEN-003
title: Agents never approve
status: active
version: 0.1.0
rev: 0
maturity: draft
area: GEN
serves: [F-GEN-1]
applies_to: [DLG-GATE-01, SCR-SESS-01]
source: [SRC-2#UXR-GEN-003, SRC-2#UXD-7]
hash: 8a4fe86ba3d1
pins: [definition@0.2.0]
---

C1: Gate controls (Approve, Request changes, Reject, Waive) MUST exist only in sheets a person opens; no app MUST send them to an agent session, and an agent's command MUST NOT be able to set `approved`.
C2: An agent session's terminal or transcript MUST NOT render a control that decides a gate.
V1: Attempt `sio issues label <n> --set approved --actor agent:implementer`; it is refused and the app shows the refusal.
V2: Search every dock and transcript view for gate buttons; there are none.
