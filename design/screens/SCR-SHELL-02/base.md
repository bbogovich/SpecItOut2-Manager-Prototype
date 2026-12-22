---
id: SCR-SHELL-02
title: Sidebar
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SHELL
kind: Pane
serves: [F-SHELL-1, F-SHELL-3]
satisfies: [F-SHELL-1.AC1, F-SHELL-1.AC2, F-SHELL-3.AC4]
uses: [APP-6, PAT-2]
source: [SRC-2#SCR-SHELL-02, SRC-2#UXD-3]
hash: 463f597d6a1c
pins: [definition@0.2.0]
---

E1: Inbox | the number of decisions waiting on the acting role, in all projects of the workspace | row with a badge; selecting opens the Inbox (SCR-SHELL-06); ⇧⌘I
E2: Activity | what the agents and other people did lately across the workspace, newest first | selecting opens the activity view; unread count as a badge
E3: Products | each product of the workspace with its tiers: Definition, Design, Specification and the Implementations, each with its version, or its pin for an implementation | disclosure rows; a badge counts decisions waiting in that project; selecting sets the window's project context (UC-SET-04)
E4: Prototypes | each VibeItOut project of the workspace | rows with a badge for questions waiting; selecting sets the context; a prototype is never shown under a product
E5: Agents | every running agent session of the workspace: state dot, name and task | click attaches the session in the dock (SCR-SESS-01); a session waiting for a person flashes amber and counts in the Inbox; double-click opens SCR-SESS-02
E6: Library | Docs, Vault, Reports | selecting opens the documentation viewer (SCR-DOC-01), the vault and the reports; apps that do not own one show it read-only or open the owning app (UC-NAV-11)
S1: state empty workspace: no projects → one row, "Add projects…", opening the setup window (SCR-SET-01)
S2: state not applicable: this app does not work on a project's kind (BuildItOut and a prototype, VibeItOut and a product) → the row is shown dimmed and its context menu offers Open in <App> (UC-NAV-11)
S3: state collapsed: window narrower than 960 points → the sidebar is hidden and opens as a popover from the toolbar
I1: entry: always visible in the main window (SCR-SHELL-01); ⌃⌘S hides or shows it
I2: right-click on a project offers Open in New Window (UC-SHELL-01), Reveal in Finder, Open in Terminal and Copy path
I3: ⌘1…⌘8 change the view of the selected project, not the selection in the sidebar
A1: A row is read as "CallSheet-macOS, implementation, 2 decisions waiting"; a session as "Implementer, working on #41"
A2: A session's state is also written in the row's text so colour is never the only signal (UXR-GEN-018)
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Sidebar", id: "SCR-SHELL-02", device: .fit, chrome: "none")

HStack(alignment: .top, spacing: 24) {
VStack(alignment: .leading, spacing: 10) {
  Label("Inbox", systemImage: "tray").badge(3).id("E1")
  Label("Activity", systemImage: "bell").badge(4).id("E2")
  VStack(alignment: .leading, spacing: 4) {
    Text("PRODUCTS").font(.caption).foregroundStyle(.secondary)
    Label("CallSheet", systemImage: "shippingbox")
    Label("  Definition 0.4.0", systemImage: "doc.text").badge(1)
    Label("  Design 0.3.1", systemImage: "square.on.square")
    Label("  Specification 1.2.0", systemImage: "list.bullet.rectangle")
    Label("  CallSheet-macOS · pin 1.2.0", systemImage: "hammer").badge(2)
  }.id("E3")
  VStack(alignment: .leading, spacing: 4) {
    Text("PROTOTYPES").font(.caption).foregroundStyle(.secondary)
    Label("ShotList-Prototype", systemImage: "bolt.horizontal").badge(1)
    Label("RunOfShow-Prototype", systemImage: "bolt.horizontal")
  }.id("E4")
  VStack(alignment: .leading, spacing: 4) {
    Text("AGENTS").font(.caption).foregroundStyle(.secondary)
    SessionRow(name: "Implementer · working", task: "#41", state: "working")
    SessionRow(name: "Run · waiting for you", task: "needs answer", state: "waiting")
    SessionRow(name: "Reviewer · idle", task: "", state: "idle")
  }.id("E5")
  VStack(alignment: .leading, spacing: 4) {
    Text("LIBRARY").font(.caption).foregroundStyle(.secondary)
    Label("Docs", systemImage: "book")
    Label("Vault", systemImage: "lightbulb")
    Label("Reports", systemImage: "chart.bar")
  }.id("E6")
}
.padding(12).frame(width: 260)
VStack(alignment: .leading, spacing: 10) {
  Text("In BuildItOut the same sidebar dims what the app does not work on").font(.caption).foregroundStyle(.secondary)
  Label("CallSheet-macOS", systemImage: "hammer").badge(2)
  Label("ShotList-Prototype · Open in VibeItOut", systemImage: "bolt.horizontal").foregroundStyle(.secondary)
}
.padding(12).frame(width: 300)
}
<!-- file: prose.md -->
The sidebar is the same in every app of the suite. It shows the whole workspace; each app dims what it does not work on and offers to open it in the app that does.
