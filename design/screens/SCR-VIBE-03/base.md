---
id: SCR-VIBE-03
title: As-built site with changes
status: active
version: 0.1.0
rev: 0
maturity: draft
area: VIBE
kind: View
serves: [F-VIBE-5]
satisfies: [F-VIBE-5.AC1, F-VIBE-5.AC2, F-VIBE-5.AC3, F-VIBE-5.AC4]
uses: [APP-3, SCR-DOC-01, PAT-6, PAT-9]
source: [SRC-4#16, SRC-10#annotations]
hash: 58dabbbf2bb0
pins: [definition@0.2.0]
---

E1: Site page | the built page of the chosen tier at the current version | scrolls; blocks and clauses are selectable; changed blocks are highlighted
E2: Changed strip | count and time of the last look | click lists the changed items; Mark all as seen moves the pointer
E3: Prompt about this | the selected item, clause or code line | opens the sheet (DLG-VIBE-03); also ⌥⌘A and the context menu
E4: Changed list | items changed since the last look with the kind of change | click scrolls to the item with the change against the old version
S1: state build failed: `vio-docs build` failed → last good build with a banner and Show log (PAT-5)
S2: state nothing changed: no changes → "Nothing changed since 09:40" and the last three changes
S3: state frozen: graduated → read-only; Prompt about this is not offered (UXR-VIBE-002)
I1: entry: ⌘3, or an ID chip anywhere
I2: Compare versions… picks two versions of a tier and lists the items added, changed and retired
I3: Source files open in a code view with the same Prompt about this action; the code view has no edit action (UXR-VIBE-001)
A1: A changed block is announced as "Changed, clause C2 of R-SHOT-004"
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "As-built site with changes", id: "SCR-VIBE-03", device: .desktop, chrome: "none")

SIOWindow(app: "VibeItOut", context: "ShotList-Prototype", views: ["Prompt", "Run", "Site", "Health"], view: "Site", role: "Prototyper", selection: "ShotList-Prototype", inbox: 1) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) {
      Picker("Tier", selection: "Specification") { Text("Definition"); Text("Design"); Text("Specification"); Text("Implementation") }.pickerStyle(.segmented)
      Spacer()
      Pill(text: "7 changed since 09:40", tint: "#e8590c").id("E2")
      Button("Compare versions…", systemImage: "arrow.triangle.2.circlepath")
      Button("Mark all as seen")
    }
    VStack(alignment: .leading, spacing: 8) {
      Text("R-SHOT-004 Sort shots by scene").font(.title3)
      HStack(spacing: 6) { Pill(text: "changed", tint: "#e8590c"); Text("0.8.0 → 0.9.0").font(.caption).foregroundStyle(.secondary) }
      Text("C1: The list is sorted by scene number, then by shot number.")
      Text("C2: A drag handle on each row reorders shots inside a scene.").background("#fff3bf")
      HStack { Button("Prompt about this", systemImage: "bubble.left").buttonStyle(.borderedProminent).id("E3"); Text("⌥⌘A").font(.caption).foregroundStyle(.secondary) }
      Text("TC-12 Reordering keeps scene numbers unchanged.").font(.callout)
    }
    .padding(12).border(.separator).cornerRadius(6).id("E1")
    Spacer()
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Changed since last look").font(.headline)
    Row("R-SHOT-004", subtitle: "changed · C2 added")
    Row("UC-LIST-02", subtitle: "new")
    Row("SCR-LIST-01", subtitle: "changed · E4 added")
  }
  .padding(10).frame(width: 260).id("E4")
} terminal: {
  AgentDock(tabs: ["Chat · vibe-change"], lines: ["Waiting for a prompt."])
}
<!-- file: prose.md -->
The as-built site with changed-since-last-look marks and Prompt about this on any block.
