---
id: SCR-TRC-01
title: Forward and backward trace
status: active
version: 0.1.0
rev: 0
maturity: draft
area: TRC
kind: View
serves: [F-TRC-1]
satisfies: [F-TRC-1.AC1, F-TRC-1.AC2, F-TRC-1.AC3]
uses: [PAT-4, APP-6]
source: [SRC-2#SCR-TRC-01]
hash: 6b9200095d62
pins: [definition@0.2.0]
---

E1: Query | an ID, a file or a symbol | typing finds the item; a dropped file traces back; Direction picks back, both or forward; Cost shows implementation cost per requirement
E2: Upstream | features and designs that this item cites | chips with title and version cited
E3: Item | the chosen item | highlighted; its version and status
E4: Downstream issues | issues that cite this item through `--spec-ref` or links | chip, state pill and version
E5: Evidence | commits, test cases and documentation | commit hash with its trailers; a missing item drawn dashed with "not found"
E6: Inspector | the selected item | its wording at the cited and the current version; Open in <app> goes to its owning app (APP-7)
S1: state not found: the ID does not exist → "No item F-99 in this workspace" with the nearest IDs
S2: state outside: a link into a project not in the workspace → the item shown with its qualified ID and Add project…
S3: state loading: the chain is being composed from the issue and doc clients → progress per source; partial results show
I1: entry: Trace in the sidebar; Trace in an ID chip's menu (⌥⌘T); Trace to requirement on a file
I2: Arrow keys move between items; Return opens the selected one in its owning app
A1: The trace is a tree for VoiceOver: "R-CAL-004, downstream, issue 41, verified"
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Forward and backward trace — SpecItOut", id: "SCR-TRC-01", device: .desktop, chrome: "none")

SIOWindow(app: "SpecItOut", views: ["Define", "Specify", "Release", "Trace"], view: "Trace", role: "Architect", selection: "Trace") content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack { Text("Trace").font(.title2); TextField("ID, file or symbol", text: "R-CAL-004").frame(width: 220); Toggle("Cost", isOn: false); Spacer(); Picker("Direction", selection: "Both") { Text("Back"); Text("Both"); Text("Forward") }.pickerStyle(.segmented) }.id("E1")
    HStack(alignment: .top, spacing: 14) {
      VStack(alignment: .leading, spacing: 4) { Text("Feature").font(.caption).foregroundStyle(.secondary); IDChip(id: "F-12"); Text("Call times").font(.caption); Text("Design").font(.caption).foregroundStyle(.secondary); IDChip(id: "UC-DEF-05"); IDChip(id: "SCR-DEF-03") }.id("E2")
      VStack(alignment: .leading, spacing: 4) { Text("Requirement").font(.caption).foregroundStyle(.secondary); IDChip(id: "R-CAL-004").background("#e7f5ff"); Text("v1.2.0").font(.caption) }.id("E3")
      VStack(alignment: .leading, spacing: 4) { Text("Issue").font(.caption).foregroundStyle(.secondary); IDChip(id: "#41"); Pill(text: "verified", tint: "#2f9e44"); IDChip(id: "#57"); Pill(text: "in-review", tint: "#1c7ed6") }.id("E4")
      VStack(alignment: .leading, spacing: 4) { Text("Commit · test · docs").font(.caption).foregroundStyle(.secondary); Text("a1b2c3d Spec-Ref R-CAL-004").font(.caption).monospaced(); IDChip(id: "TC-12"); Text("TC-13 — not found").font(.caption).foregroundStyle("#e03131") }.id("E5")
      VStack(alignment: .leading, spacing: 4) { Text("Release").font(.caption).foregroundStyle(.secondary); Pill(text: "1.3.0 planned", tint: "#868e96") }
    }
    .padding(8).border(.separator)
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) { Text("R-CAL-004").font(.headline); Text("Notify members within one minute of a call-time change.").font(.callout); Text("Cited at 1.1.0, now 1.2.0").font(.caption).foregroundStyle("#f08c00"); Button("Open in SpecItOut").buttonStyle(.borderedProminent) }
  .padding(10).frame(width: 300).id("E6")
} terminal: {
  AgentDock()
}
<!-- file: prose.md -->
The trace of one item in both directions, composed from citations, issue links, commit trailers and ledgers.
