---
id: SCR-ARC-01
title: Architect queue
status: active
version: 0.1.0
rev: 0
maturity: draft
area: ARC
kind: View
serves: [F-ARC-1, F-ARC-3]
satisfies: [F-ARC-1.AC1, F-ARC-3.AC3]
uses: [APP-5, APP-6, SCR-SHELL-06]
source: [SRC-2#SCR-ARC-01]
hash: 1b52dfdd0ae7
pins: [definition@0.2.0]
---

E1: Queue | designs awaiting a verdict, features to evaluate, features awaiting architect review, spec-ready items and architecture items | grouped by kind, oldest first; a review row shows whether the impact analysis has run and how many specification issues are pending
E2: Evidence inspector | the selected row's item, report and the action it needs | the primary action is Give verdict…, Review, Declare spec-ready or Open in SpecItOut
E3: Ownership note | decisions that belong to other roles | Product Owner gates open in SpecItOut
S1: state empty: nothing waits → "Nothing waits on you as Architect" and what agents are doing
I1: entry: ⌘1; the home view of ArchItOut after the Inbox
I2: Return opens the owning screen (SCR-ARC-02, SCR-ARC-04 or DLG-ARC-04)
A1: Rows are read as "Verdict, SCR-CALL-02, design, waiting one day"
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Architect queue", id: "SCR-ARC-01", device: .desktop, chrome: "none")

SIOWindow(app: "ArchItOut", context: "CallSheet ▸ CallSheet-Spec", views: ["Queue", "Review", "Architecture", "Watch"], view: "Queue", role: "Architect", selection: "Inbox", inbox: 4) content: {
  VStack(alignment: .leading, spacing: 8) {
    Text("Waiting on you as Architect").font(.title2)
    List {
      Row("Verdict · SCR-CALL-02 Department list", subtitle: "design · 1 day · feasible drafted", detail: "verdict").selected()
      Row("Review · F-12 Call times per department", subtitle: "flagged · impact analysis not run · 3 specification issues pending", detail: "review")
      Row("Evaluate · F-15 Shot list import", subtitle: "optional · advisory", detail: "evaluate")
      Row("Spec-ready · F-09 Crew roster", subtitle: "applied in 1 of 2 targets", detail: "spec-ready")
      Row("Draft · A-DATA-3 Roster model", subtitle: "architecture item · drafted", detail: "item")
    }
    .id("E1")
    Text("Open in SpecItOut for Product Owner gates").font(.caption).foregroundStyle(.secondary).id("E3")
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Evidence").font(.headline)
    IDChip(id: "SCR-CALL-02")
    Text("Feasible, drafted by verdict-drafter").font(.caption)
    Button("Give verdict…").buttonStyle(.borderedProminent)
  }
  .padding(10).frame(width: 280).id("E2")
} terminal: {
  AgentDock(tabs: ["verdict-drafter · SCR-CALL-02"], lines: ["⏺ draft verdict: feasible; owner M-ROSTER"])
}
<!-- file: prose.md -->
Everything that waits on the architect, in one list.
