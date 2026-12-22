---
id: SCR-SHELL-04
title: "Inspector: trace and decisions"
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SHELL
kind: Pane
serves: [F-SHELL-1]
satisfies: [F-SHELL-1.AC3]
uses: [APP-6, PAT-1, PAT-4]
source: [SRC-2#SCR-SHELL-04]
hash: bf6faac34587
pins: [definition@0.2.0]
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
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Inspector: trace and decisions", id: "SCR-SHELL-04", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  HStack { IDChip(id: "F-12"); Text("Call times per department").font(.headline) }
  HStack(spacing: 6) { Pill(text: "ready", tint: "#f08c00"); Pill(text: "1 suspect", tint: "#e8590c") }.id("E1")
  Divider()
  VStack(alignment: .leading, spacing: 4) {
    Text("Trace").font(.subheadline)
    HStack(spacing: 4) { Text("Upstream").font(.caption).foregroundStyle(.secondary); IDChip(id: "SRC-2") }
    HStack(spacing: 4) { Text("Downstream").font(.caption).foregroundStyle(.secondary); IDChip(id: "UC-DEF-05"); IDChip(id: "R-CAL-004"); IDChip(id: "#41") }
    Text("AC3 has no covering test").font(.caption).foregroundStyle("#e8590c")
  }.id("E2")
  Divider()
  VStack(alignment: .leading, spacing: 4) {
    Text("Decisions").font(.subheadline)
    Text("Request changes · ben as Product Owner · 5 days ago").font(.caption)
    Text("Resubmitted by agent definition-author · 4 days ago").font(.caption)
  }.id("E3")
  Divider()
  VStack(alignment: .leading, spacing: 4) {
    Text("Evidence").font(.subheadline)
    Text("Review report · 4 checks passed").font(.caption)
    Button("Diff against 0.4.0  ⌘D", systemImage: "plus.forwardslash.minus")
  }.id("E4")
  Button("Decide…  ⌘↩").buttonStyle(.borderedProminent).id("E5")
}
.padding(12).frame(width: 320)
<!-- file: prose.md -->
The inspector answers three questions about the item in front of the person: where it stands, what it connects to, and who decided what.
