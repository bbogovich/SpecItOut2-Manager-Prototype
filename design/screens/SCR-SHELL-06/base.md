---
id: SCR-SHELL-06
title: "Inbox: awaiting my decision"
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SHELL
kind: View
serves: [F-NAV-1, F-NAV-4]
satisfies: [F-NAV-1.AC1, F-NAV-1.AC2, F-NAV-1.AC3, F-NAV-1.AC4, F-NAV-1.AC7]
uses: [APP-6, PAT-1, PAT-8, PAT-9]
source: [SRC-2#SCR-SHELL-06, SRC-2#UXD-23]
hash: 6a72dfe581f0
pins: [definition@0.2.0]
---

E1: Header | the acting role and the number of decisions waiting on it, with a control to list all my roles | text and a pop-up; changing the role is DLG-SHELL-02
E2: Decision list | every decision waiting on the acting role in every project: items at ready for the role's gate, questions at needs-clarification, agents waiting, failed runs, suspects on my items | grouped by project, oldest waiting first; a row shows kind, ID chip, title, age and owning app
E3: Row owned elsewhere | a decision whose gate belongs to another app of the suite | the row shows the app's name and the button Open in <App>; selecting still shows the evidence (UC-NAV-11)
E4: Digest | after an unattended run: what ran, which checks passed, what waits (V2) | a collapsible strip above the list; absent when nothing ran unattended
E5: Evidence inspector | the selected row's item, its diff or report, checks and what deciding changes (SCR-SHELL-04) | read-only; the primary action is Decide… or Open in <App>
E6: Primary action | Decide… for a decision this app owns | ⌘↩ opens the gate sheet (DLG-GATE-01); the row leaves the list when the decision is recorded
S1: state empty: nothing waits → "Nothing waits on you as Developer" with the agents now working and the next gates they will reach
S2: state stale: a project's list could not be read → that project's group shows a banner naming the failed command with Retry and Show log (PAT-5, DLG-CMN-04)
S3: state evidence missing: a gate has no evidence yet → the row is marked "Evidence missing"; Decide… is not offered and the inspector says what produces it
S4: state changed meanwhile: a listed item changed → the row is marked "Changed"; the sheet will ask for a fresh review (PAT-9)
S5: state agents: an agent waits on a person → the row shows the question's first line and the button Answer… (SCR-SESS-01)
I1: entry: Inbox in the sidebar (⇧⌘I); the home view of every app (APP-6); opening from a notification selects the row
I2: ↑ and ↓ move through rows; ⌘↩ decides; Return opens the item in its home view; ⌥Return opens it in a new window
I3: a chained gate (UC-NAV-08) opens the sheet at step 1 of the following steps; the list shows a "chain of 3" tag on the first row
I4: a row owned by another app opens there with Open in <App> (⌥⌘O); if that app is not installed the item opens read-only here (UC-NAV-11)
A1: Rows are read as "Approve, feature F-12, CallSheet definition, waiting two days, SpecItOut"; an owner other than this app is spoken last
A2: The row's kind is written in text; its colour is never the only cue (UXR-GEN-018)
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Inbox — SpecItOut", id: "SCR-SHELL-06", device: .desktop, chrome: "none")

SIOWindow(app: "SpecItOut", views: ["Define", "Specify", "Release", "Trace"], view: "Define", role: "Product Owner", selection: "Inbox", context: "CallSheet") content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack { Text("Waiting on you as Product Owner").font(.title2); Text("3 decisions").font(.callout).foregroundStyle(.secondary); Spacer(); Button("All my roles", systemImage: "chevron.up.down") }.id("E1")
    Text("Ran while you were away: 3 sessions, 11 checks passed, 2 decisions now wait").font(.caption).padding(6).border(.separator).cornerRadius(6).id("E4")
    List {
      Section("CallSheet definition") {
        Row("Approve · F-12 Call times per department", subtitle: "feature · waiting 2 days · chain of 2", detail: "SpecItOut").selected()
        Row("Approve · F-12.CR-1 Rounding rule", subtitle: "change request · waiting 5 h", detail: "SpecItOut")
      }
      Section("CallSheet-macOS") {
        Row("Answer · #57 Which time zone for call times?", subtitle: "needs-clarification · waiting 3 h", detail: "BuildItOut")
      }.id("E3")
    }
    .id("E2")
    .ref("F-NAV-1.AC1")
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 8) {
    Text("Evidence").font(.headline)
    HStack { IDChip(id: "F-12"); Pill(text: "ready", tint: "#f08c00") }
    Text("Definition review: 4 checks passed. Approving makes F-12 defined and raises 2 suspects on designs.").font(.caption)
    Button("Diff against 0.4.0  ⌘D")
    Button("Decide…  ⌘↩").buttonStyle(.borderedProminent).id("E6")
  }
  .padding(10).frame(width: 300).id("E5")
} terminal: {
  AgentDock(tabs: ["Definition-author · F-14", "Terminal"], lines: ["⏺ Reading feature F-14", "  ✓ 3 requirements drafted"])
}
<!-- file: prose.md -->
The Inbox is the home view of every app. It is the answer to "what is waiting on me" across the whole workspace, and it is where a decision either happens or is handed to the app that owns it.
