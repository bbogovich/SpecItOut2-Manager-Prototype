---
id: SCR-DEF-07
title: Release readiness and go/no-go
status: active
version: 0.1.2
rev: 4
maturity: draft
area: DEF
kind: View
serves: [F-DEL-2]
satisfies: [F-DEL-2.AC1, F-DEL-2.AC2, F-DEL-2.AC5]
uses: [APP-1, PAT-1, PAT-4]
source: [SRC-2#SCR-DEF-07, SRC-2#UXD-34]
hash: e37327c14187
pins: [definition@0.2.0]
refs: [DLG-GATE-01, F-9, UC-DEL-06]
---

E1: Decide release… | the Release gate | primary; disabled while blockers remain, with a reason, unless the person has chosen Override and given one; opens the gate sheet (DLG-GATE-01)
E2: Readiness list | each work item and fix since the last release with its check result from `sio release check` | rows are clean, warning or blocks; the header counts "3 of 6 clean"; a row opens its cause in the inspector
E3: Release notes | the draft notes and their provenance | Edit notes opens the editor; the preview shows the notes as the release will record them
E4: Severity and notice | the severity at or above which open bugs block | changing it recomputes the list; a fixed notice says a recorded release cannot be changed
E5: Cause inspector | the selected row's cause: the bugs, reviews or suspects behind it | read-only; chips open the items
S1: state no-candidate: nothing is accepted since the last release → "Nothing to release" and the last release record
S2: state recorded: the candidate was decided Go → the view shows the release record with its tag, read-only; there is no edit
S3: state stale: the check failed to run → banner with the failed command and Retry (PAT-5)
I1: entry: Release in the view picker (⌘3); an Inbox row "Decide release 1.3.0"
I2: the tabs Readiness, Notes and History show the checks, the notes and the earlier release records
I3: New release candidate opens the candidate dialog listing accepted items to include (UC-DEL-06)
I4: Open on a blocker opens the item in its owning app (APP-7)
A1: The list is read as "Feature F-9, blocks, two bugs open at high"; the count is text, not only a bar
