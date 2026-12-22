---
id: DLG-DEF-02
title: New change request
status: active
version: 0.1.2
rev: 3
maturity: draft
area: DEF
kind: Sheet
serves: [F-DEF-1]
satisfies: [F-DEF-1.AC2, F-DEF-1.AC3, F-DEF-1.AC5]
uses: [PAT-5, PAT-4]
over: SCR-DEF-02
source: [SRC-2#DLG-DEF-02, SRC-2#UC-DEF-05]
hash: 4b5e5242e12a
pins: [definition@0.2.0]
refs: [SCR-DEF-01, SCR-DEF-02]
---

E1: Kind | Additive or Revision | Additive adds criteria; Revision replaces criteria and enables E2; the sheet explains both when the person is unsure
E2: Supersedes | the feature's current acceptance criteria | shown for Revision; at least one must be ticked; a criterion already superseded by an open change request carries a warning naming it
E3: Summary | one line | required; becomes the change request's title
E4: Why | free text | required; says the reason, not the wording
E5: File change request | creates the definition issue | primary; disabled for a Revision that supersedes nothing, with "A revision must name what it supersedes"; files a change-request issue at triage and closes the sheet
S1: state failed: the filing command failed → the sheet stays open with the error and Retry; nothing is filed (PAT-5)
S2: state in-flight: the feature is specifying or later → a note says the request is its own work item and its batches depend on the base's
I1: entry: Change request… in the feature detail's breadcrumb, the Item menu or a card's context menu (SCR-DEF-02, SCR-DEF-01)
I2: Cancel or Esc closes; ⌘↩ files when enabled
A1: The kind control is a radio group; the superseded list is a group of checkboxes with each criterion's ID read first
