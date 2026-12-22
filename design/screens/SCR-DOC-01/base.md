---
id: SCR-DOC-01
title: Documentation site viewer
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DOC
kind: View
serves: [F-DOC-1, F-DOC-2, F-DOC-4]
satisfies: [F-DOC-1.AC2, F-DOC-1.AC3, F-DOC-1.AC4, F-DOC-2.AC1, F-DOC-4.AC4]
uses: [APP-6, PAT-6, PAT-9]
source: [SRC-2#SCR-DOC-01, SRC-8#docs, SRC-10#annotations]
hash: c2ec62c19c85
pins: [definition@0.2.0]
---

E1: Toolbar | the project's tiers and versions | tier picker; version picker (Current, released versions, Unreleased); Changes toggle shows what changed since the last look; Annotate toggle arms annotation (⇧⌘A)
E2: Page list | the site's navigation | a dot on pages changed since the last look; an amber mark on pages with annotations
E3: Page | the built site in a web view | links inside the site stay; links outside open in the system browser; changed blocks show a green bar
E4: Annotated block | the person's annotations | amber bar and tint; a selected annotation scrolls to its block
E5: Annotation list | the annotations on this page | each row shows kind, first words and state (draft, filed, stale); File… sends the selected ones (UC-DOC-03)
S1: state building: the first build → progress with the client's command
S2: state failed: the build failed → the client's error with Show log and Retry; the last good build remains (DLG-CMN-04)
S3: state pinned: an older version → banner "Pinned: 1.1.0 — read-only" and annotation is off
S4: state no site: the project has no documentation tier → "This project has no documentation" with the tiers it could have
S5: state stale annotations: marks needing attention → the list header shows "1 needs attention" (UC-DOC-06)
I1: entry: Docs in the sidebar (⌘D); a doc link from an ID chip; Open site from a project row
I2: Annotate on: blocks outline on hover; click marks a block; selecting text and choosing Annotate marks the selection (UC-DOC-02)
I3: Clicking an annotation in the list scrolls the page to it; clicking a filed chip opens the issue
I4: ⌘F finds in the page; ⌘[ and ⌘] go back and forward
A1: The page is exposed to VoiceOver as the site renders it; annotation bars are described as "annotation, change request"
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Documentation site viewer — SpecItOut", id: "SCR-DOC-01", device: .desktop, chrome: "none")

SIOWindow(app: "SpecItOut", views: ["Define", "Specify", "Release", "Trace"], view: "Specify", role: "Spec Maintainer", selection: "Docs") content: {
  VStack(alignment: .leading, spacing: 0) {
    HStack(spacing: 8) {
      Picker("Tier", selection: "Specification") { Text("Definition"); Text("Design"); Text("Specification"); Text("Implementation") }.pickerStyle(.segmented)
      Picker("Version", selection: "Current") { Text("Current"); Text("1.2.0"); Text("1.1.0") }
      Spacer()
      Toggle("Changes since 1.1.0", isOn: true)
      Toggle("Annotate", isOn: true)
    }
    .padding(8).id("E1")
    Divider()
    HStack(alignment: .top, spacing: 0) {
      VStack(alignment: .leading, spacing: 4) {
        Text("Pages").font(.caption).foregroundStyle(.secondary)
        Label("Overview", systemImage: "doc.text")
        HStack { Label("Call times", systemImage: "doc.text"); Circle().fill("#2f9e44").frame(width: 7, height: 7) }
        Label("Departments", systemImage: "doc.text")
        Label("Export", systemImage: "doc.text")
      }
      .padding(8).frame(width: 150).id("E2")
      VStack(alignment: .leading, spacing: 8) {
        Text("Call times").font(.title2)
        Text("A call time is the hour a department must be on set. It is entered per department and per shooting day.").padding(6).background("#e6fcf5").id("E3")
        Text("Changing a call time notifies every member of the department within one minute.").padding(6).background("#fff4e0").border("#f08c00").id("E4")
        Text("The grid shows one row per department.")
      }
      .padding(12).frame(maxWidth: .infinity)
      VStack(alignment: .leading, spacing: 6) {
        Text("Annotations (3)").font(.headline)
        Row("Notify within one minute — how?", subtitle: "clarification · draft")
        Row("Add late-call rule", subtitle: "change request · draft").selected()
        Row("Typo in grid text", subtitle: "stale · text changed")
        Button("File…", systemImage: "paperplane").buttonStyle(.borderedProminent)
      }
      .padding(8).frame(width: 240).id("E5")
    }
    .frame(maxHeight: .infinity)
  }
} inspector: {
  EmptyView()
} terminal: {
  AgentDock(tabs: ["Spec author · F-14"], lines: ["⏺ Waiting for a request from the viewer"])
}
<!-- file: prose.md -->
The reading view for any tier's site, built outside the repository, with annotation and the changes since the last look.
