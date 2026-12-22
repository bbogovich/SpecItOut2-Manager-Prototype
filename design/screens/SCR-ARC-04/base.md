---
id: SCR-ARC-04
title: Architect review
status: active
version: 0.1.0
rev: 0
maturity: draft
area: ARC
kind: View
serves: [F-ARC-2]
satisfies: [F-ARC-2.AC1, F-ARC-2.AC2, F-ARC-2.AC3, F-ARC-2.AC4]
uses: [APP-5, PAT-1, PAT-2]
source: [SRC-2#SCR-ARC-04]
hash: 7ee6dbd268e9
pins: [definition@0.2.0]
---

E1: Impact summary | architecture and data-model items added, changed or removed by the feature | each links to the Architecture view
E2: Integrity results | each check as passing or failing | a failing check is listed with its rule
E3: Requirement mapping | each planned requirement mapped to the architecture items it touches | read-only; a requirement mapped to nothing is marked
E4: Approve requirements… | opens the gate sheet (DLG-GATE-01) | disabled until the analysis has run; Send feedback… opens DLG-ARC-03
E5: Parent issue | the flagged feature's parent issue and its requirement sub-issues | needs a client command not yet in the plugins (UXQ-1)
S1: state not run: no analysis → the summary is empty with Run review
S2: state running: the review session is working → progress and the dock tab (PAT-2)
I1: entry: Review in the queue (⌘2)
A1: Checks are read with their result first
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Architect review", id: "SCR-ARC-04", device: .desktop, chrome: "none")

SIOWindow(app: "ArchItOut", context: "CallSheet ▸ CallSheet-Spec", views: ["Queue", "Review", "Architecture", "Watch"], view: "Review", role: "Architect", selection: "Inbox", inbox: 4) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack { Text("F-12 Call times per department").font(.title3); Pill(text: "architect review", tint: "#7048e8"); Spacer(); Button("Run review", systemImage: "play.fill") }
    VStack(alignment: .leading, spacing: 4) {
      Text("Impact on architecture and data model").font(.headline)
      Row("M-CALL added", subtitle: "data model · CallTime, Department link")
      Row("A-SCHED changed", subtitle: "component · adds notify-affected")
    }
    .id("E1")
    VStack(alignment: .leading, spacing: 4) {
      Text("Integrity checks").font(.headline)
      Label("References resolve", systemImage: "checkmark.circle.fill")
      Label("Layer rule: no UI-to-data call", systemImage: "exclamationmark.triangle.fill")
    }
    .id("E2")
    VStack(alignment: .leading, spacing: 4) {
      Text("Requirements mapped onto architecture").font(.headline)
      Row("R-CAL-004 call time per department", subtitle: "→ M-CALL, A-SCHED")
      Row("R-CAL-005 affected crew shown", subtitle: "→ A-SCHED")
    }
    .id("E3")
    HStack { Button("Open in Architecture"); Spacer(); Button("Send feedback…"); Button("Approve requirements…").buttonStyle(.borderedProminent).id("E4") }
    Spacer()
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Parent issue").font(.headline)
    IDChip(id: "#61")
    Text("3 requirement sub-issues").font(.caption)
  }
  .padding(10).frame(width: 260).id("E5")
} terminal: {
  AgentDock(tabs: ["architecture-reviewer · F-12"], lines: ["⏺ integrity: 1 warning (layer rule)"])
}
<!-- file: prose.md -->
The architect review: impact on the architecture, integrity checks, requirement mapping and the approval.
