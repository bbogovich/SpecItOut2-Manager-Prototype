---
id: DLG-IMPL-01
title: Accept batch
status: active
version: 0.1.0
rev: 0
maturity: draft
area: IMPL
kind: Sheet
serves: [F-IMPL-1]
satisfies: [F-IMPL-1.AC3, F-IMPL-1.AC4]
uses: [PAT-1, APP-2]
source: [SRC-2#DLG-IMPL-01]
over: SCR-IMPL-01
hash: 70c7c3ccfe56
pins: [definition@0.2.0]
---

E1: Batch issues | the issues of the batch with requirement, priority, dependencies and wave | each can be ticked or unticked; an issue's title opens its detail
E2: Agent statement | the queue-analyst agent's statement of open questions | quoted; when it lists a question the primary button is disabled
E3: Accept batch | the primary button | plans each ticked issue in dependency order and comments who accepted, then closes
S1: state open-question: the statement lists a question → Accept batch is disabled; the hover quotes the question
S2: state partial: some issues cannot be planned → they are listed with reasons after the others were planned
I1: entry: Accept batch… on a batch band (SCR-IMPL-01); ⌘↩ accepts when enabled; Esc cancels
A1: The sheet is read as 'Accept batch, 4 issues for F-12, no open questions'
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Accept batch — BuildItOut", id: "DLG-IMPL-01", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  Text("Accept batch for F-12").font(.headline)
  Text("Planning these issues puts them in the queue. It does not approve them.").font(.caption).foregroundStyle(.secondary)
  VStack(alignment: .leading, spacing: 6) {
    Checkbox("#40 Add call-time model · R-CAL-004 · high · wave 1", isOn: true)
    Checkbox("#41 Add call-time grid · R-CAL-004, R-CAL-006 · high · wave 2 · after #40", isOn: true)
    Checkbox("#57 Departments without a call time · R-CAL-007 · medium · wave 2", isOn: true)
    Checkbox("#58 Export the call sheet to PDF · R-CAL-010 · medium · wave 3 · after #41", isOn: true)
  }.id("E1")
  VStack(alignment: .leading, spacing: 4) {
    Text("queue-analyst: open questions").font(.subheadline)
    Text("None. All four issues cite their requirements, and the dependencies form a chain without a cycle.").font(.callout)
  }.padding(8).border(.separator).cornerRadius(6).id("E2")
  HStack {
    Spacer()
    Button("Cancel")
    Button("Accept batch").buttonStyle(.borderedProminent).id("E3")
  }
}
.padding(16).frame(width: 560)
<!-- file: prose.md -->
The developer reads the batch once and plans it.
