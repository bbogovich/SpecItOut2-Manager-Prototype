---
id: UC-NAV-03
title: Open any ID
status: active
version: 0.1.0
rev: 0
maturity: draft
area: NAV
persona: [all]
serves: [F-NAV-2]
realizes: [F-NAV-2.UC-1]
satisfies: [F-NAV-2.AC1, F-NAV-2.AC2, F-NAV-2.AC4]
screens: [DLG-SHELL-01, SCR-SHELL-03, SCR-TRC-01]
source: [SRC-2#UC-NAV-03]
hash: 37ab7802a3ac
pins: [definition@0.2.0]
---

G1: Get from an identifier to the item it names, in any project, in one step.
P1: A workspace with projects is open.
T1: The person clicks an ID chip anywhere (PAT-4), or opens quick open (⌘K) and types or pastes an ID, or selects an ID in another application and chooses Services ▸ Look up in SpecItOut.
S1: The ID is resolved: F-, UC-, SCR-, R-, #issue, V-, ADR- and qualified forms such as `CallSheet-Spec:R-CAL-004` (DLG-SHELL-01).
S2: Clicking a chip opens the item in its home view; ⌘-click opens its trace (SCR-TRC-01); right-click offers Copy ID, Copy citation and Open on site.
S3: Quick open shows the match at the top of the list; Return opens it.
S4: When the item belongs to another app, the row says so and opens it there (UC-NAV-11).
X1: S1 — the ID matches in several projects → the list shows each with its project; the person chooses.
X2: S1 — the ID resolves to nothing → "No item with this ID" and the projects searched, with a button to search text instead (UC-NAV-04).
X3: S1 — a project could not be read → the result says which, naming the failed command (DLG-CMN-04).
O1: The item is open with its derived status; nothing is changed or recorded.
W1: `sio-docs show <ID>` or `vio-docs show <ID>`; `sio issues show <n>`.
