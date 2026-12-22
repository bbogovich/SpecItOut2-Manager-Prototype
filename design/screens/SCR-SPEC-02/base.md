---
id: SCR-SPEC-02
title: Incoming batches and spec issues
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SPEC
kind: View
serves: [F-SPEC-1]
satisfies: [F-SPEC-1.AC1, F-SPEC-1.AC2, F-SPEC-1.AC3]
uses: [APP-1, PAT-4]
source: [SRC-2#SCR-SPEC-02]
hash: 0184f0934fa0
pins: [definition@0.2.0]
---

E1: Batches | requirements pushed from the definition, grouped by the work item they serve | each row shows the work item, requirement count, definition version, age and state: ready to draft, drafting, held for architect
E2: Other incoming | clarifications, corrections, proposed test cases and page-split proposals filed in the specification | each row shows type, citation, author and state; a row opens its detail
E3: Take into drafting | starts the spec-author agent on the selected batch | primary; disabled with the reason for a batch held for architect review or already drafting
S1: state empty: nothing incoming → "No incoming requirements" and the current specification version
S2: state held: a batch awaits the architect → the row says "held for architect" and the inspector names what is missing
S3: state stale: a refresh failed → banner naming the failed command with Retry (PAT-5)
I1: entry: Specify in the view picker (⌘2), the Incoming list is the Maintainer's home
I2: Take into drafting starts an agent session (DLG-SESS-01) and, when it finishes, the batch's change set opens in SCR-SPEC-03
I3: a row's ID chip opens the issue; a clarification row opens the annotation's page (SCR-SPEC-01)
A1: A row is read as "Batch for F-12, four requirements from definition 0.4.0, ready to draft"
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Incoming batches — SpecItOut", id: "SCR-SPEC-02", device: .desktop, chrome: "none")

SIOWindow(app: "SpecItOut", context: "CallSheet ▸ CallSheet-Spec", views: ["Define", "Specify", "Release", "Trace"], view: "Specify", role: "Specification Maintainer", selection: "  Specification 1.2.0", inbox: 2) content: {
  VStack(alignment: .leading, spacing: 8) {
    Text("Incoming").font(.title2)
    Text("Batches from the definition").font(.headline)
    List {
      Row("F-12 · Call times per department", subtitle: "4 requirements · from definition 0.4.0 · 2 hours", detail: "ready to draft").selected()
      Row("F-14 · Export a call sheet as PDF", subtitle: "3 requirements · from definition 0.5.0 · 1 day", detail: "held for architect")
      Row("F-9 · Shoot day calendar", subtitle: "2 requirements · drafting · spec-author working", detail: "drafting")
    }.id("E1").ref("F-SPEC-1.AC1")
    Text("Other incoming issues").font(.headline)
    List {
      Row("#63 clarification · every crew member includes freelancers?", subtitle: "annotation on R-CAL-004 · ana", detail: "triage")
      Row("#61 test case · edge test found a gap in R-CAL-002", subtitle: "from CallSheet-macOS", detail: "triage")
    }.id("E2")
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("F-12 batch").font(.headline)
    HStack { IDChip(id: "F-12"); Pill(text: "def 0.4.0", tint: "#868e96") }
    Text("R-CAL-004 call time per department (revision)").font(.caption)
    Text("R-CAL-009 default call time (new)").font(.caption)
    Text("R-CAL-010 night shoot call time (new)").font(.caption)
    Text("R-CAL-011 call time copy (new)").font(.caption)
    Button("Take into drafting").buttonStyle(.borderedProminent).id("E3")
  }
  .padding(10).frame(width: 280)
} terminal: {
  AgentDock(tabs: ["Spec author · F-9", "Terminal"], lines: ["⏺ sdd-specify F-9", "⏺ sio change validate 58  ok"])
}
<!-- file: prose.md -->
The incoming work of a specification: what the definition pushed and what readers filed.
