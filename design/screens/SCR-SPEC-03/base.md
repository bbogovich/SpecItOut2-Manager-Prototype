---
id: SCR-SPEC-03
title: Change set review
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SPEC
kind: View
serves: [F-SPEC-2, F-SPEC-4]
satisfies: [F-SPEC-2.AC1, F-SPEC-2.AC3, F-SPEC-4.AC1, F-SPEC-4.AC3]
uses: [APP-1, PAT-1, PAT-3, SCR-DOC-03]
source: [SRC-2#SCR-SPEC-03, SRC-2#UXD-33]
hash: 4b8f4fccb408
pins: [definition@0.2.0]
---

E1: Approve change set… | the Specify gate | primary; visible to the Architect only; disabled with the reason while no item is ready; opens the gate sheet (DLG-GATE-01) on the ready items
E2: Item list | the drafted items with kind and state: drafted, reviewed, ready, failing | selecting an item shows its diff; Mark ready is available to the Maintainer on a reviewed item with a clean check
E3: Diff | the base text against the draft for clauses, prose and test cases | changed lines are marked with text signs as well as colour; Edit changes the draft in place; Comment… sends feedback to the spec-author agent
E4: Exclusion notice | the items left out of the decision and why | lists failing or not-ready items; shown only when some are
E5: Evidence | the reviewer's pass, the checker's findings and the items that will become suspect | read-only; chips open the items
S1: state no-changes: nothing drafted yet → "No drafts yet" with Take into drafting (SCR-SPEC-02)
S2: state base-changed: the base moved since the drafts were begun → each affected item shows "Base changed" with Compare three ways and Rebase draft
S3: state applying: apply is running after approval → the list shows each item as applying with the agent's tab
S4: state read-only: the person is not the Architect → Approve change set… is not shown and the reason is in the header
I1: entry: an Inbox row "Approve change set for F-12"; Open change set in SCR-SPEC-02
I2: ⌘↩ opens the gate sheet when E1 is enabled (DLG-GATE-01)
I3: the architect's detail of a feature flagged for review opens in ArchItOut (SCR-ARC-04, APP-7)
A1: A diff line is read as "removed" or "added" before its text; states are read with the item ID
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Change set review — SpecItOut", id: "SCR-SPEC-03", device: .desktop, chrome: "none")

SIOWindow(app: "SpecItOut", context: "CallSheet ▸ CallSheet-Spec", views: ["Define", "Specify", "Release", "Trace"], view: "Specify", role: "Architect", selection: "  Specification 1.2.0", inbox: 2) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) {
      Text("Change set for F-12").font(.title2)
      Pill(text: "ready for approval", tint: "#f08c00")
      Text("1.2.0 → 1.3.0").font(.caption).foregroundStyle(.secondary)
      Spacer()
      Button("Approve change set…").buttonStyle(.borderedProminent).id("E1").ref("F-SPEC-4.AC1")
    }
    HStack(alignment: .top, spacing: 10) {
      List {
        Row("R-CAL-004 revision", subtitle: "3 clauses changed · 2 test cases", detail: "ready").selected()
        Row("R-CAL-009 new", subtitle: "5 clauses · 3 test cases", detail: "ready")
        Row("R-CAL-010 new", subtitle: "4 clauses · 2 test cases", detail: "ready")
        Row("R-CAL-011 new", subtitle: "check: C3 names no condition", detail: "failing")
      }.frame(width: 300).id("E2")
      VStack(alignment: .leading, spacing: 6) {
        HStack { IDChip(id: "R-CAL-004"); Text("Base 1.2.0 → draft").font(.caption).foregroundStyle(.secondary) }
        Text("− C2: The calendar stores one call time for each shoot day.").font(.caption).foregroundStyle("#e03131")
        Text("+ C2: The calendar stores one call time for each department on a shoot day.").font(.caption).foregroundStyle("#2f9e44")
        Text("  C3: A call time is a time of day in the shoot's time zone.").font(.caption)
        Text("+ TC-CAL-011: A department with no call time inherits the day's default.").font(.caption).foregroundStyle("#2f9e44")
      }.frame(maxWidth: .infinity, alignment: .topLeading).padding(8).border(.separator).cornerRadius(6).id("E3").ref("F-SPEC-2.AC1")
    }
    Text("R-CAL-011 fails the check; it is left out of the decision until it is ready.").font(.caption).foregroundStyle("#e03131").id("E4")
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Evidence").font(.headline)
    Text("spec-reviewer: passed 3 of 4").font(.caption)
    Text("Check: 1 finding").font(.caption)
    Text("Will become suspect: SCR-12, TC-MAC-30").font(.caption).foregroundStyle(.secondary)
    Button("Comment…")
  }
  .padding(10).frame(width: 250).id("E5")
} terminal: {
  AgentDock(tabs: ["Spec author · F-12", "Terminal"], lines: ["⏺ sio change validate 62", "  R-CAL-011 C3: names no condition", "⏺ revising R-CAL-011"])
}
<!-- file: prose.md -->
The change set as the architect and the maintainer see it: every draft against its base, with the evidence for one decision.
