---
id: SCR-CST-01
title: Cost report
status: active
version: 0.1.0
rev: 0
maturity: draft
area: CST
kind: View
serves: [F-CST-1, F-SESS-5]
satisfies: [F-CST-1.AC1, F-CST-1.AC2, F-CST-1.AC3, F-CST-1.AC4]
uses: [APP-6]
source: [SRC-2#SCR-RPT-01]
hash: adaaf30bdb83
pins: [definition@0.2.0]
---

E1: Controls | the cost client's dimensions | By requirement, issue, task, model or agent; period; Export CSV
E2: Table | `sio-cost report --by <dimension>` | rows with tokens, requests and the price when pricing is configured; a row opens the issue or requirement
E3: Total | the sum of the table | tokens and price; names where pricing comes from
S1: state no data: nothing recorded → "No cost recorded yet" with the plugin command that records it
S2: state no pricing: no `pricing` in the settings → no price column; a note says how to set it
S3: state stale: the client failed → banner with the command and Retry (DLG-CMN-04)
I1: entry: Reports in the sidebar; Open cost report from a session (UC-SESS-06)
A1: Table columns are labelled; totals are announced
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Cost report — SpecItOut", id: "SCR-CST-01", device: .desktop, chrome: "none")

SIOWindow(app: "SpecItOut", views: ["Define", "Specify", "Release", "Trace"], view: "Release", role: "Solo", selection: "Reports") content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack { Text("Cost").font(.title2); Spacer(); Picker("By", selection: "requirement") { Text("requirement"); Text("issue"); Text("task"); Text("model"); Text("agent") }.pickerStyle(.segmented); Picker("Period", selection: "November") { Text("November"); Text("October") }; Button("Export CSV", systemImage: "square.and.arrow.up") }.id("E1")
    Table {
      TableRow { Text("Requirement").bold(); Text("Issues").bold(); Text("Tokens").bold(); Text("Price").bold() }
      TableRow { IDChip(id: "R-CAL-004"); Text("3"); Text("1.2M"); Text("$14.80") }
      TableRow { IDChip(id: "R-CAL-009"); Text("1"); Text("310k"); Text("$3.10") }
      TableRow { Text("no requirement").foregroundStyle(.secondary); Text("2"); Text("96k"); Text("$0.90") }
    }
    .id("E2")
    Text("Total 1.6M tokens · $18.80 · priced from ~/.claude/specitout.json").font(.caption).foregroundStyle(.secondary).id("E3")
  }
  .padding(12)
} inspector: {
  EmptyView()
} terminal: {
  AgentDock()
}
<!-- file: prose.md -->
Cost by the dimensions the cost client records. It replaces the report page of the first design.
