---
id: UC-DEF-11
title: Put a work item on hold or resume it
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DEF
persona: [PER-PO]
serves: [F-DEF-4]
realizes: [F-DEF-4.UC-1]
satisfies: [F-DEF-4.AC1, F-DEF-4.AC2]
screens: [DLG-DEF-03, SCR-DEF-01]
source: [SRC-2#UC-DEF-11]
hash: 67c9c783af2e
pins: [definition@0.2.0]
---

G1: Put a work item on hold so that it leaves the active stages, and resume it in the same state.
P1: The work item is in a stage before Accepted and is not already on hold or withdrawn.
T1: The person chooses Put on hold… in the card's context menu or the feature detail's Item menu.
S1: The Hold or withdraw sheet opens on Hold (DLG-DEF-03) showing the item, its stage and its open downstream issues.
S2: The person writes a reason and may set a date to be reminded; presses Put on hold.
S3: The app labels the definition issue deferred and each open downstream issue it owns deferred (`sio issues label`); the card shows the on-hold overlay in its stage (SCR-DEF-01).
S4: To resume, the person chooses Resume in the card's context menu; the deferred labels are replaced by the labels the issues had before.
X1: S3 — a downstream issue is in progress under a running queue entry → it is locked; the sheet shows the lock and holds the other issues; the entry is cancelled only on the person's choice (`sio issues cancel`).
X2: S4 — an upstream change since the hold made the item suspect → it resumes with the suspect overlay and the Inbox row reads "Resumed with changes".
O1: A comment with the reason and the acting role is recorded; the previous labels are kept in the issue's history so that resume restores them.
K1: None.
W1: `sio issues label N --set deferred --actor human:ana`, comment the reason, and later `sio issues label N --set <previous>`. Holding a work item as one object needs a client command not yet in the plugins (UXQ-1).
