---
id: SCR-VIBE-02
title: Prompt view
status: active
version: 0.1.0
rev: 0
maturity: draft
area: VIBE
kind: View
serves: [F-VIBE-2]
satisfies: [F-VIBE-2.AC1, F-VIBE-2.AC2, F-VIBE-2.AC3, F-VIBE-2.AC4, F-VIBE-2.AC5, F-VIBE-2.AC6]
uses: [APP-3, PAT-2, PAT-6]
source: [SRC-4#16]
hash: 87ef432b1c21
pins: [definition@0.2.0]
---

E1: Last prompt | the prompt, its classification and the documents version before and after | read-only; Show full transcript opens the dock tab
E2: Created or changed | ID chips of the items the prompt wrote, and the issues filed at ready | each chip opens its item in the Site view; an issue chip opens it in the Run view
E3: No-code note | whether any source file changed | always "No code was changed" while a prompt is handled; there is no edit-code action in this view (UXR-VIBE-001)
E4: Selected item | the chip chosen in E2, its title and what it cites | Open in Run or Open in Site
S1: state empty: new prototype → the description is placed in the dock's prompt line, not sent
S2: state waiting for trust: the folder is not trusted by Claude → "Claude is waiting for you to answer the folder trust prompt in the terminal"; the prompt is held (SCR-SESS-01)
S3: state working: the session is handling a prompt → the dock tab shows working; E2 shows items as they are recorded
S4: state frozen: graduated → the view is read-only and the prompt line is hidden (UXR-VIBE-002)
I1: entry: ⌘1; a prompt sent from Prompt about this (DLG-VIBE-03) arrives with its citation
I2: Plan from a document… opens a file chooser and starts the plan (UC-VIBE-03)
I3: "Queue after each prompt" queues the filed issues as planned when the prompt is done
A1: Chips are read as "Requirement R-SHOT-004, created"
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Prompt view", id: "SCR-VIBE-02", device: .desktop, chrome: "none")

SIOWindow(app: "VibeItOut", context: "ShotList-Prototype", views: ["Prompt", "Run", "Site", "Health"], view: "Prompt", role: "Prototyper", selection: "ShotList-Prototype", inbox: 1) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack { Text("Prompt").font(.title2); Spacer(); Button("Plan from a document…", systemImage: "doc.badge.plus"); Checkbox("Queue after each prompt") }
    VStack(alignment: .leading, spacing: 4) {
      Text("Last prompt · 14:20").font(.caption).foregroundStyle(.secondary)
      Text("Let me sort the shot list by scene and add a drag handle to re-order shots.")
      Text("Classified: feature · documents 0.8.0 → 0.9.0").font(.caption).foregroundStyle(.secondary)
    }
    .padding(8).border(.separator).cornerRadius(6).id("E1")
    VStack(alignment: .leading, spacing: 6) {
      Text("Created or changed by this prompt").font(.headline)
      HStack(spacing: 6) { IDChip(id: "F-3"); IDChip(id: "UC-LIST-02"); IDChip(id: "SCR-LIST-01"); IDChip(id: "R-SHOT-004"); IDChip(id: "TC-12") }
      Text("Issues filed at ready").font(.caption).foregroundStyle(.secondary)
      HStack(spacing: 6) { IDChip(id: "#41"); IDChip(id: "#42") }
    }
    .padding(8).id("E2")
    Text("No code was changed. Code changes only when an issue runs.").font(.caption).foregroundStyle(.secondary).id("E3")
    Spacer()
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Selected").font(.headline)
    IDChip(id: "#41")
    Text("Sort shots by scene").font(.callout)
    Text("Quotes the prompt, cites R-SHOT-004").font(.caption).foregroundStyle(.secondary)
    Button("Open in Run").buttonStyle(.borderedProminent)
  }
  .padding(10).frame(width: 260).id("E4")
} terminal: {
  AgentDock(tabs: ["Chat · vibe-change", "Terminal"], lines: ["> Let me sort the shot list by scene and add a drag handle to re-order shots.", "⏺ classify: feature", "⏺ define F-3 · design UC-LIST-02, SCR-LIST-01 · specify R-SHOT-004 (TC-12)", "⏺ vio issues create … --label ready  → #41, #42", "Ask anything about the prototype, or describe a change…"])
}
<!-- file: prose.md -->
The Prompt view: the chat session in an enlarged dock, with the items each prompt changed.
