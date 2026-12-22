---
id: DLG-SHELL-01
title: Quick open and search
status: active
version: 0.1.2
rev: 3
maturity: draft
area: SHELL
kind: Popover
serves: [F-NAV-2]
satisfies: [F-NAV-2.AC1, F-NAV-2.AC3, F-NAV-2.AC4, F-NAV-2.AC5]
uses: [APP-6, PAT-4]
source: [SRC-2#DLG-SHELL-01]
hash: bb61bcf19cd4
pins: [definition@0.2.0]
refs: [DLG-CMN-04, R-CAL-004]
---

E1: Field | one text field: an ID, a title, words, or a command | results update while typing; a scope token (`in:CallSheet-Spec`, `type:issue`) narrows
E2: Scope | the projects searched, defaulting to every project of the workspace | a pop-up; the scope in use is always visible in the field row
E3: Results | items, issues, pages, notes, commands, each with ID chip, title, snippet and project | grouped; ↑ and ↓ select; Return opens; ⌥Return opens in a new window; a result owned by another app says "Opens in BuildItOut"
E4: Preview | the selected result's first lines and status | read-only; shown beside the list when there is room
S1: state empty query: nothing typed → the last searches and the open items of the sittings
S2: state no match: nothing found → "No result for 'term'", the scopes searched and an offer to widen
S3: state unresolved ID: a well-formed ID that names nothing → "No item with this ID" and the projects searched
S4: state partial: a source could not be read → results from the others and a line naming the failed command (DLG-CMN-04)
I1: entry: ⌘K from anywhere in any app; Services ▸ Look up in SpecItOut with text selected elsewhere; the chip menu's Open
I2: Esc closes without opening; a pasted citation (`CallSheet-Spec:R-CAL-004`) goes to the item at once
A1: Each result is read as "Requirement R-CAL-004, Call times rounding, CallSheet-Spec, 3 of 12"; the field announces the count of results as it changes
