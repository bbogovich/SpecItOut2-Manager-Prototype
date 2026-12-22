---
id: SCR-IMPL-01
title: Queue by work item
status: active
version: 0.1.0
rev: 0
maturity: draft
area: IMPL
kind: View
serves: [F-IMPL-1, F-IMPL-2]
satisfies: [F-IMPL-1.AC1, F-IMPL-1.AC2, F-IMPL-1.AC3, F-IMPL-1.AC7]
uses: [PAT-2, PAT-4, PAT-9, APP-2, APP-6]
source: [SRC-2#SCR-IMPL-01]
hash: 09f32db46cad
pins: [definition@0.2.0]
---

E1: Work item groups | implementation issues grouped by work item, in the order `sio plan` records | a header shows the work item chip, title, a count per label and the group's next action; groups collapse
E2: Issue rows | `sio issues list` joined with `sio issues queue` | a row shows ID chip, title, priority, label pill, queue entry state and one next action button; needs-clarification rows are amber; a waiting row names the issue it waits for; Return opens the issue (SCR-IMPL-02)
E3: Batch band | a work item whose issues are at ready with no planned entries | reads 'Batch of 4 issues filed by queue-analyst, not accepted'; Accept batch… opens DLG-IMPL-01
E4: Queue controls | the entries of the queue and the plan | Run next starts the next runnable issue in a new session; Start queue runs entries in order, one new session each, and stops at the first question or failure; Add task opens a task issue form for the work item
E5: Needs review group | issues at triage or feedback-provided | Triage starts the issue-reviewer agent over them through DLG-SESS-01
E6: Next strip | derived from the rows above | one sentence naming the next action for the whole project, as a link that performs it
S1: state empty: no implementation issues → 'Nothing to implement'; spec-ready work items are listed with Decompose
S2: state stale: a refresh failed → banner naming the failed command with Retry and Show log (PAT-5)
S3: state waiting-on-person: every runnable issue waits for an answer or a review → the next strip lists the answers and reviews, and Start queue is disabled
S4: state running: a session holds an entry → its row shows the session dot and the issue is locked; Start queue shows 'Running · stops at first question'
I1: entry: Queue in the view picker (⌘1); the home view for the Developer (APP-8)
I2: Selecting a row shows the issue detail in the inspector (SCR-IMPL-02)
I3: ⌘↩ on a batch band or on a ready issue opens the sheet that decides it (DLG-IMPL-01, DLG-SESS-01); Esc closes it
I4: Answer… on an amber row opens DLG-IMPL-02; Review on an in-review work item opens Review (SCR-REV-01, ⌘3)
I5: Changes made elsewhere update rows within five seconds (PAT-9)
A1: Rows are read as 'Issue 41, Add call-time grid, ready, planned, next action Run'; label and entry state are text, not only colour
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Queue by work item — BuildItOut", id: "SCR-IMPL-01", device: .desktop, chrome: "none")

SIOWindow(app: "BuildItOut", context: "CallSheet ▸ CallSheet-macOS", views: ["Queue", "Sessions", "Review", "Verify", "Bugs", "Ledger"], view: "Queue", role: "Developer", selection: "CallSheet-macOS") content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) {
      Text("Queue").font(.title2)
      Spacer()
      HStack(spacing: 6) {
        Button("Add task", systemImage: "plus")
        Button("Run next", systemImage: "play.fill")
        Button("Start queue", systemImage: "forward.fill").buttonStyle(.borderedProminent)
      }.id("E4")
    }
    HStack(spacing: 6) {
      Image(systemName: "arrow.right.circle")
      Text("Next: answer #57 on F-12, then run #41").font(.callout)
    }.padding(6).border(.separator).cornerRadius(6).id("E6")
    VStack(alignment: .leading, spacing: 6) {
      HStack(spacing: 8) {
        IDChip(id: "F-12"); Text("Call times per department").font(.headline)
        Text("6 issues · 1 in-progress · 1 needs-clarification · 4 ready").font(.caption).foregroundStyle(.secondary)
        Spacer()
        Text("Next: answer #57").font(.caption)
      }
      List {
        Row("#40 Add call-time model", subtitle: "R-CAL-004 · high · wave 1", detail: "done").id("E2")
        Row("#41 Add call-time grid", subtitle: "R-CAL-004, R-CAL-006 · high · wave 2 · in-progress, session running", detail: "Open session").selected()
        Row("#57 Departments without a call time", subtitle: "R-CAL-007 · medium · needs-clarification, entry failed (clarification)", detail: "Answer…")
        Row("#58 Export the call sheet to PDF", subtitle: "R-CAL-010 · medium · ready, waits for #41", detail: "Wait for #41")
      }
    }.id("E1")
    VStack(alignment: .leading, spacing: 6) {
      HStack(spacing: 8) {
        IDChip(id: "F-14"); Text("Crew availability calendar").font(.headline)
        Spacer()
        Button("Accept batch…").buttonStyle(.borderedProminent)
      }
      Text("Batch of 4 issues filed by queue-analyst, not accepted").font(.callout).padding(6).border(.separator).cornerRadius(6).id("E3")
    }
    VStack(alignment: .leading, spacing: 4) {
      Text("Needs review").font(.headline)
      HStack(spacing: 8) { Text("#61 Crew photo upload fails"); Pill(text: "triage", tint: "#868e96"); Spacer(); Button("Triage") }
    }.id("E5")
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("#41 Add call-time grid").font(.headline)
    HStack { Pill(text: "in-progress", tint: "#1c7ed6"); Pill(text: "entry in-progress", tint: "#2f9e44") }
    Text("Select a row to read the issue.").font(.caption).foregroundStyle(.secondary)
  }.padding(10).frame(width: 300)
} terminal: {
  AgentDock(tabs: ["Implementer · #41", "Terminal"])
}
<!-- file: prose.md -->
The Developer's home. One list, grouped by work item, saying what to do next and doing it.
