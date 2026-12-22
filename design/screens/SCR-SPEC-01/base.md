---
id: SCR-SPEC-01
title: Specification document with annotations
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SPEC
kind: View
serves: [F-SPEC-3, F-SPEC-4]
satisfies: [F-SPEC-3.AC2, F-SPEC-3.AC3, F-SPEC-4.AC4, F-SPEC-4.AC5]
uses: [SCR-DOC-01, PAT-6, PAT-4, ST-8]
source: [SRC-2#SCR-SPEC-01, SRC-10#annotations]
hash: 3c878ae9f51d
pins: [definition@0.2.0]
---

E1: Page bar | the page's path in the specification and its version | the breadcrumb opens the sections of the page; Annotations shows or hides the layer
E2: Annotated text | the requirement text as rendered by the specification site | selection opens the annotation composer (DLG-DOC-01); an annotated passage is highlighted; clicking one selects its note
E3: Side pane | Annotations, History and Cited by for the requirement in view | Annotations lists unfiled and filed notes; History lists versions and change records; Cited by lists citing items with suspects marked
S1: state unbuilt: no site is built for this version → "Build the site" runs `sio-docs build` and shows its output
S2: state moved: an annotation's quote no longer matches after a rebuild → the note is listed as moved with the old quote and the nearest passage
S3: state stale: the build failed → banner with the failed command and Retry (PAT-5)
I1: entry: Specify in the view picker (⌘2) then a requirement; any requirement ID chip in the suite opens it here
I2: File as clarification on a note creates the clarification issue (UC-SPEC-03); the note then shows its issue chip
I3: a row in Cited by opens the item; a suspect row offers Confirm unchanged (DLG-TRC-01)
I4: Compare opens two versions of the requirement against each other
A1: Highlights are also marked by an underline and listed in the side pane, so colour is not the only cue
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Specification document — SpecItOut", id: "SCR-SPEC-01", device: .desktop, chrome: "none")

SIOWindow(app: "SpecItOut", context: "CallSheet ▸ CallSheet-Spec", views: ["Define", "Specify", "Release", "Trace"], view: "Specify", role: "Specification Maintainer", selection: "  Specification 1.2.0", inbox: 2) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) {
      Text("Specification 1.2.0 ▸ Calendar ▸ Call times").font(.caption).foregroundStyle(.secondary)
      Spacer()
      Pill(text: "1.2.0", tint: "#868e96")
      Button("Annotations", systemImage: "bubble.left")
    }.id("E1")
    VStack(alignment: .leading, spacing: 8) {
      HStack { IDChip(id: "R-CAL-004"); Text("Call time per department").font(.title3) }
      Text("The calendar stores one call time for each department on a shoot day.").font(.callout)
      Text("A call time is a time of day in the shoot's time zone; it applies to every crew member of the department, including night shoots.").font(.callout).background("#fff3bf").id("E2").ref("F-SPEC-3.AC1")
      Text("TC-CAL-011  A department with no call time inherits the day's default.").font(.caption).foregroundStyle(.secondary)
    }.padding(10).border(.separator).cornerRadius(6)
    Text("Rendered from the specification site at version 1.2.0. Select text to annotate.").font(.caption).foregroundStyle(.secondary)
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 8) {
    SegmentedControl(items: ["Annotations", "History", "Cited by"], selected: "Annotations")
    VStack(alignment: .leading, spacing: 4) {
      HStack { Pill(text: "unfiled", tint: "#f08c00"); Text("ana").font(.caption) }
      Text("\"including night shoots\" — is a night shoot's time local to the location?").font(.caption)
      Button("File as clarification").buttonStyle(.borderedProminent)
    }.padding(8).border(.separator).cornerRadius(6)
    VStack(alignment: .leading, spacing: 4) {
      HStack { Pill(text: "filed", tint: "#2f9e44"); IDChip(id: "#63") }
      Text("\"every crew member\" — includes freelancers?").font(.caption)
    }.padding(8).border(.separator).cornerRadius(6)
    Text("History: 1.2.0 revision · 1.0.0 added").font(.caption).foregroundStyle(.secondary)
  }
  .padding(10).frame(width: 280).id("E3")
} terminal: {
  AgentDock(tabs: ["Terminal"], lines: ["⏺ sio notes add --page specification/calendar/R-CAL-004 --body \"…\"", "⏺ sio issues create --type clarification --anchor-json …"])
}
<!-- file: prose.md -->
The rendered specification is the documentation viewer with the annotation layer and the requirement's history beside it.
