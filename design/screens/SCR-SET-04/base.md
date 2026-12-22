---
id: SCR-SET-04
title: "Project settings: roles, identities, pins"
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SET
kind: Sheet
serves: [F-SET-4, F-INIT-2]
satisfies: [F-SET-4.AC1, F-SET-4.AC3, F-SET-4.AC4, F-SET-4.AC5, F-INIT-2.AC3, F-INIT-2.AC4, F-INIT-2.AC5]
uses: [PAT-3]
over: SCR-SET-02
source: [SRC-2#SCR-SET-04]
hash: d96ec06c4383
pins: [definition@0.2.0]
---

E1: Roles | `roles` of the project's `sdd.json` | a row per role with handle chips; Add chooses from the organization's aliases; a chip's remove button removes the handle
E2: Pins | `upstream` pins of the project and the latest released version of each upstream tier | pinned version, latest version and Move pin…; the version list is the upstream's released versions
E3: Pin effect | the change between the two versions and the suspect count | shown when a version is chosen; Move pin is disabled while it computes
E4: Documentation audience | `docs` audience of the project | public, internal or public-site; public is refused for a private repository with the reason
E5: Change preview | the diff of `sdd.json` | read-only; updates as the controls change; this is what Save writes
E6: Save and commit | the diff | writes `sdd.json` and commits with the acting alias; Cancel discards
S1: state unchanged: nothing edited → Save is disabled
S2: state backwards pin: the chosen version is older than the pin → the effect line warns and Move pin asks to confirm
S3: state dirty tree: the project has uncommitted changes → Save explains and does not write
I1: entry: Project settings… in the Workspace manager (SCR-SET-02) or from the project's context menu (⌥⌘,); a pin badge in the sidebar opens it on Pins
I2: signed decisions (UC-SET-12) add a Signing section here later
A1: Each chip reads 'ana, Developer, remove'; the diff is available as text to VoiceOver
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Project settings: roles, identities, pins", id: "SCR-SET-04", device: .fit, chrome: "none")

struct RoleRow: View {
  var role: String
  var handles: [String]
  var body: some View {
    HStack(spacing: 8) {
      Text(role).font(.callout).frame(width: 140, alignment: .leading)
      ForEach(handles) { h in Chip(h) }
      Spacer()
      Button("Add", systemImage: "plus")
    }
    .padding(.vertical, 2)
  }
}

VStack(alignment: .leading, spacing: 10) {
  HStack { Text("CallSheet-macOS").font(.title3); Pill(text: "implementation", tint: "#0c8599"); Spacer(); Text("acting as ana: Developer").font(.caption).foregroundStyle(.secondary) }
  Text("Roles").font(.headline)
  List {
    RoleRow(role: "Product Owner", handles: ["ana"])
    RoleRow(role: "Architect", handles: ["cleo"])
    RoleRow(role: "Developer", handles: ["ana", "ben"])
    RoleRow(role: "Reviewer", handles: ["ben"])
    RoleRow(role: "QA", handles: ["dee"])
  }
  .frame(height: 150).id("E1").ref("F-SET-4.AC1")
  Text("Handles are aliases. Real names and emails stay in the organization's private data.").font(.caption).foregroundStyle(.secondary)
  Text("Pins").font(.headline)
  List {
    HStack { Text("Specification").frame(width: 140, alignment: .leading); IDChip(id: "CallSheet-Spec"); Text("pinned 1.2.0").font(.caption); Pill(text: "1.3.0 available", tint: "#f08c00"); Spacer(); Button("Move pin…") }
  }
  .frame(height: 44).id("E2").ref("F-INIT-2.AC3")
  Text("Moving to 1.3.0 changes 4 items; 6 of this project's items would become suspect.").font(.caption).id("E3").ref("F-INIT-2.AC4")
  Text("Documentation site").font(.headline)
  HStack { Picker("Audience", selection: "internal") { Text("internal") }; Text("public is refused: the repository is private").font(.caption).foregroundStyle(.secondary) }.id("E4")
  Text("Change to .specitout/sdd.json").font(.headline)
  CodeBlock("  \"roles\": {\n    \"developer\": [\"ana\", \"ben\"],\n+   \"qa\": [\"dee\"]\n  }").id("E5").ref("F-SET-4.AC3")
  HStack { Spacer(); Button("Cancel"); Button("Save and commit").buttonStyle(.borderedProminent).id("E6") }
}
.padding(16)
.frame(width: 640)
<!-- file: prose.md -->
A sheet over the Workspace manager for one project: who holds which role by handle, which upstream version the project pins to and what moving the pin would change, and the audience of its documentation site. The change to `sdd.json` is always shown before it is saved.
