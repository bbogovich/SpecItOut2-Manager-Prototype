---
id: SCR-DEF-07
title: Release readiness and go/no-go
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DEF
kind: View
serves: [F-DEL-2]
satisfies: [F-DEL-2.AC1, F-DEL-2.AC2, F-DEL-2.AC5]
uses: [APP-1, PAT-1, PAT-4]
source: [SRC-2#SCR-DEF-07, SRC-2#UXD-34]
hash: dc7fddad8938
pins: [definition@0.2.0]
---

E1: Decide release… | the Release gate | primary; disabled while blockers remain, with a reason, unless the person has chosen Override and given one; opens the gate sheet (DLG-GATE-01)
E2: Readiness list | each work item and fix since the last release with its check result from `sio release check` | rows are clean, warning or blocks; the header counts "3 of 6 clean"; a row opens its cause in the inspector
E3: Release notes | the draft notes and their provenance | Edit notes opens the editor; the preview shows the notes as the release will record them
E4: Severity and notice | the severity at or above which open bugs block | changing it recomputes the list; a fixed notice says a recorded release cannot be changed
E5: Cause inspector | the selected row's cause: the bugs, reviews or suspects behind it | read-only; chips open the items
S1: state no-candidate: nothing is accepted since the last release → "Nothing to release" and the last release record
S2: state recorded: the candidate was decided Go → the view shows the release record with its tag, read-only; there is no edit
S3: state stale: the check failed to run → banner with the failed command and Retry (PAT-5)
I1: entry: Release in the view picker (⌘3); an Inbox row "Decide release 1.3.0"
I2: the tabs Readiness, Notes and History show the checks, the notes and the earlier release records
I3: New release candidate opens the candidate dialog listing accepted items to include (UC-DEL-06)
I4: Open on a blocker opens the item in its owning app (APP-7)
A1: The list is read as "Feature F-9, blocks, two bugs open at high"; the count is text, not only a bar
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Release readiness — SpecItOut", id: "SCR-DEF-07", device: .desktop, chrome: "none")

SIOWindow(app: "SpecItOut", context: "CallSheet ▸ CallSheet-macOS", views: ["Define", "Specify", "Release", "Trace"], view: "Release", role: "Product Owner", selection: "  CallSheet-macOS", inbox: 3) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) {
      Text("Release candidate 1.3.0").font(.title2)
      Pill(text: "candidate", tint: "#868e96")
      Text("since v1.2.0").font(.caption).foregroundStyle(.secondary)
      Spacer()
      Button("Decide release…").buttonStyle(.borderedProminent).disabled(true).id("E1").ref("F-DEL-2.AC2")
    }
    SegmentedControl(items: ["Readiness", "Notes", "History"], selected: "Readiness")
    HStack(alignment: .top, spacing: 12) {
      VStack(alignment: .leading, spacing: 6) {
        Text("3 of 6 clean").font(.headline)
        List {
          Row("F-7 Location notes", subtitle: "accepted · review approved", detail: "clean")
          Row("F-8 Cast and crew roster", subtitle: "accepted · review waived by ben", detail: "clean")
          Row("F-9 Shoot day calendar", subtitle: "2 bugs open at high", detail: "blocks").selected()
          Row("F-10 Share a sheet by link", subtitle: "acceptance 3 of 5", detail: "blocks")
          Row("F-11 Crew contact list", subtitle: "suspect: F-11.AC2 changed", detail: "blocks")
          Row("Fixes: #52, #55", subtitle: "closed since v1.2.0", detail: "clean")
        }.id("E2")
      }.frame(maxWidth: .infinity, alignment: .topLeading)
      VStack(alignment: .leading, spacing: 6) {
        Text("Release notes (draft)").font(.headline)
        Text("Added: location notes, cast and crew roster. Fixed: sheet totals after a day is removed (#52).").font(.caption)
        Text("Drafted by release-scribe from 5 accepted work items.").font(.caption).foregroundStyle(.secondary)
        Button("Edit notes")
      }.frame(width: 300).padding(8).border(.separator).cornerRadius(6).id("E3")
    }
    HStack(spacing: 8) {
      Text("Severity at or above").font(.caption)
      Picker("Severity", selection: "high") { Text("critical"); Text("high"); Text("medium") }.pickerStyle(.menu)
      Spacer()
      Text("A recorded release cannot be changed; a mistake goes in the next release's notes.").font(.caption).foregroundStyle(.secondary)
    }.id("E4").ref("F-DEL-2.AC5")
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Why F-9 blocks").font(.headline)
    HStack { IDChip(id: "F-9"); IDChip(id: "bug #58"); IDChip(id: "bug #59") }
    Text("Two bugs at high severity are open.").font(.caption)
    Button("Open F-9")
  }
  .padding(10).frame(width: 240).id("E5")
} terminal: {
  AgentDock(tabs: ["Release scribe · 1.3.0", "Terminal"], lines: ["⏺ sio release check --since v1.2.0 --severity high", "  3 of 6 clean · 3 blockers", "⏺ drafting releases/draft-v1.3.0.md"])
}
<!-- file: prose.md -->
Where the product owner checks that a release is ready, reads its notes and decides.
