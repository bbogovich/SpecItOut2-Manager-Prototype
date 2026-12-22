---
id: SCR-IMPL-02
title: Issue detail
status: active
version: 0.1.0
rev: 0
maturity: draft
area: IMPL
kind: Pane
serves: [F-IMPL-3]
satisfies: [F-IMPL-3.AC1, F-IMPL-3.AC2, F-IMPL-3.AC3]
uses: [PAT-4, PAT-2, APP-2]
source: [SRC-2#SCR-IMPL-02]
hash: 625e4917fba0
pins: [definition@0.2.0]
---

E1: Header | the issue: number, title, type, label, priority, queue entry | label pill and entry state as text; the primary action is the issue's next action
E2: Trace chips | the issue's links, requirement references and work item | each chip opens its item in the doc viewer or trace (SCR-DOC-01, SCR-TRC-01)
E3: Specification references | `--spec-ref` citations at the version the issue cites | shown with title and version; a reference to a moved version is marked
E4: Comments | the issue's comments by person and agent, in order | read-only here; a comment box adds one under the person's actor
E5: Hand-off evidence | the agent's hand-off: tests failing then passing, the documents commit, the rescan, the challenger's result | missing parts are listed as missing, never hidden; commit and test rows open the diff (SCR-REV-03)
E6: Cost | `sio-cost report --by task` for the issue | tokens by task and model; money only when prices are configured
S1: state no evidence: the issue is before in-review → 'The agent has not handed off yet' with the session, if any
S2: state locked: an active queue entry holds the issue → edit, relabel and close are disabled with the holding run named
I1: entry: Return on a queue row (SCR-IMPL-01), a ⌘K quick open of an issue number, or a chip in any app (APP-7)
I2: Open worktree opens the issue's worktree in the person's editor, for a hand edit (UC-IMPL-13)
A1: Evidence rows are read as 'Tests failing before: 6 of 6; passing after: 6 of 6; documents commit present'
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Issue detail — BuildItOut", id: "SCR-IMPL-02", device: .desktop, chrome: "none")

SIOWindow(app: "BuildItOut", context: "CallSheet ▸ CallSheet-macOS", views: ["Queue", "Sessions", "Review", "Verify", "Bugs", "Ledger"], view: "Queue", role: "Developer", selection: "CallSheet-macOS") content: {
  VStack(alignment: .leading, spacing: 8) {
    Text("Queue").font(.title2)
    List {
      Row("#40 Add call-time model", subtitle: "R-CAL-004 · done", detail: "in-review")
      Row("#41 Add call-time grid", subtitle: "R-CAL-004, R-CAL-006 · done", detail: "in-review").selected()
      Row("#57 Departments without a call time", subtitle: "R-CAL-007", detail: "needs-clarification")
    }
  }.padding(12)
} inspector: {
  ScrollView {
    VStack(alignment: .leading, spacing: 10) {
      VStack(alignment: .leading, spacing: 4) {
        HStack { IDChip(id: "#41"); Pill(text: "in-review", tint: "#7048e8"); Pill(text: "high", tint: "#e8590c") }
        Text("Add call-time grid").font(.headline)
        Text("Queue entry: done · run r-41-a3f9 · 14 min").font(.caption).foregroundStyle(.secondary)
        Button("Review work item F-12").buttonStyle(.borderedProminent)
      }.id("E1")
      VStack(alignment: .leading, spacing: 4) {
        Text("Trace").font(.subheadline)
        HStack { IDChip(id: "F-12"); IDChip(id: "R-CAL-004"); IDChip(id: "R-CAL-006"); IDChip(id: "TC-CAL-004.2"); IDChip(id: "UC-DES-12") }
      }.id("E2")
      VStack(alignment: .leading, spacing: 4) {
        Text("Specification references").font(.subheadline)
        Text("R-CAL-004 Call time per department · spec 1.2.0").font(.caption)
        Text("R-CAL-006 Call-time grid layout · spec 1.2.0").font(.caption)
      }.id("E3")
      VStack(alignment: .leading, spacing: 4) {
        Text("Hand-off evidence").font(.subheadline)
        Label("Tests failing before: 6 of 6 · passing after: 6 of 6", systemImage: "checkmark.circle")
        Label("Documents commit present · rescan clean", systemImage: "checkmark.circle")
        Label("Challenger: no findings", systemImage: "checkmark.circle")
        Label("Ledger row for R-CAL-006: missing", systemImage: "exclamationmark.triangle")
      }.font(.caption).id("E5")
      VStack(alignment: .leading, spacing: 4) {
        Text("Cost").font(.subheadline)
        Text("implement 182k in / 21k out · challenge 40k in / 3k out").font(.caption)
        Text("Total 246k tokens · price not configured").font(.caption).foregroundStyle(.secondary)
      }.id("E6")
      VStack(alignment: .leading, spacing: 4) {
        Text("Comments").font(.subheadline)
        Text("implementer · 14 min ago · Hand-off: tests failing then passing, docs commit 3e8a1c").font(.caption)
        Text("ana · Developer · 1 h ago · Batch accepted").font(.caption)
      }.id("E4")
    }.padding(10)
  }.frame(width: 380)
} terminal: {
  AgentDock(tabs: ["Terminal"], lines: ["$ "])
}
<!-- file: prose.md -->
Everything about one issue on one page: where it comes from, what the agent did, what it cost.
