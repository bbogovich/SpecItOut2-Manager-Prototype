---
id: SCR-SHELL-04
title: "Inspector: trace and decisions"
status: active
version: 0.1.2
rev: 3
maturity: draft
area: SHELL
kind: Pane
serves: [F-SHELL-1]
satisfies: [F-SHELL-1.AC3]
uses: [APP-6, PAT-1, PAT-4]
source: [SRC-2#SCR-SHELL-04]
hash: 3f67797dd376
pins: [definition@0.2.0]
refs: [DLG-CMN-04, DLG-GATE-01, F-12, R-CAL-004, SCR-SHELL-01, SCR-TRC-01, UC-NAV-11, UXR-GEN-004, UXR-GEN-013, UXR-GEN-015, UXR-GEN-016]
---

E1: Status | the item's derived status and overlays (ST-1, ST-2, ST-3) | read-only pills with text; never editable (UXR-GEN-004)
E2: Trace | the items this one traces to and the items that trace to it, as chips grouped by layer | click opens the item; ⌘-click opens the trace (SCR-TRC-01); a criterion with no covering item shows a warning (UXR-GEN-015)
E3: Decisions | every decision taken on the item: what was decided, by whom (alias), in which role, when; a reversal is a new row | read-only; a row opens the comment it carries
E4: Evidence | the report, checks and diff the next decision rests on, with the base the diff is against | ⌘D opens the diff; the diff opens in an external tool on request (UXR-GEN-016)
E5: Primary action | the one action this item offers the acting role: Decide…, or Open in <App> when another app owns the work | ⌘↩ for Decide…; hidden when the role has none (UXR-GEN-013)
S1: state no selection: nothing selected → "Select an item" and the number of decisions waiting
S2: state loading: trace or decisions are being read → skeleton rows; the status shows at once
S3: state stale: the item changed since it was read → a strip "Changed meanwhile · Refresh" (PAT-9)
S4: state read failed: a client command failed → a line naming the command with Retry and Show log (DLG-CMN-04)
I1: entry: the inspector toggle (⌥⌘I) of the main window (SCR-SHELL-01); per-view memory: each view remembers whether it is open
I2: Decide… opens the gate sheet (DLG-GATE-01); Open in <App> follows UC-NAV-11
I3: Tab walks Status, Trace, Decisions, Evidence and the primary action
A1: Trace chips are read as "Requirement R-CAL-004, traces to feature F-12"; each decision row as "Approved by ana as Product Owner, two days ago"
