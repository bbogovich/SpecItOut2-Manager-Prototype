---
id: UC-DES-03
title: Design in MockItOut and bring the drafts back
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DES
persona: [PER-UX]
serves: [F-DES-1]
realizes: [F-DES-1.UC-1]
satisfies: [F-DES-1.AC3, F-DES-1.AC4]
screens: [SCR-DES-01, DLG-DES-02]
source: [SRC-2#UC-DES-03, SRC-6#s11]
hash: 2461a4bbcf92
pins: [definition@0.2.0]
---

G1: Open a design item, edit it as canvas, prompt or source over one file, and see the drafts and their state wherever the design is shown.
P1: A design item or a design issue exists; the designer is acting as UX Designer.
T1: Open in MockItOut from SpecItOut (DLG-DES-02), a deep link `mockitout://open?project=…&id=…&issue=…`, or the item in the Features view.
S1: MockItOut opens the item on the Canvas view with the mockup rendered (SCR-DES-01).
S2: The designer edits on the canvas, or switches to Prompt to ask the ux-designer agent, or to Source to edit the text; the three views show the same file (SCR-DES-01).
S3: The edit is held as a draft of the item; the item shows "draft" in every app of the suite within five seconds (SCR-DES-01).
S4: The designer clicks Submit change; the draft is recorded on the issue (SCR-DES-01).
X1: S1 — the item already has a draft by another session → MockItOut names the owner and opens read-only (PAT-2).
O1: A draft exists under the item and a record on the issue; the stored design is unchanged until applied.
W1: `sio change start <issue> <item>`; edit `<item>/.draft/*.mockitdown`; `mockitdown check`; `sio change record <n> --kind revision --summary "…"`; `sio change apply <n> --bump minor --summary "…"` after approval.
