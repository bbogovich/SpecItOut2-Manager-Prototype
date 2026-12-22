---
id: SCR-SHELL-01
title: Main window
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SHELL
kind: Window
serves: [F-SHELL-1, F-SHELL-2, F-SHELL-3]
satisfies: [F-SHELL-1.AC1, F-SHELL-1.AC2, F-SHELL-1.AC4, F-SHELL-1.AC5, F-SHELL-2.AC2]
uses: [APP-6, APP-1, PAT-7]
source: [SRC-2#SCR-SHELL-01, SRC-2#window-anatomy]
hash: ae797d4fb33d
pins: [definition@0.2.0]
---

E1: Sidebar | the workspace: Inbox, Activity, products with their tiers, prototypes, agents, library (SCR-SHELL-02) | selecting a row changes the content; a badge counts decisions waiting; collapses below 960 points; ⌃⌘S toggles
E2: Context menu | the workspace and project this window is about, for example CallSheet ▸ CallSheet-macOS | opens the workspace and project menu (DLG-SHELL-03); per window
E3: View picker | the views of this app (SpecItOut: Define, Specify, Release, Trace; each app lists its own, APP-1…5) | segmented; ⌘1…⌘8; remembers the last view per project
E4: Acting as | the person's role in this project | opens the Acting as menu (DLG-SHELL-02); shown as plain text when the person holds one role
E5: Search and inspector toggle | quick open and search; the inspector toggle | ⌘K opens DLG-SHELL-01; ⌥⌘I shows or hides the inspector
E6: Content | the selected view of this app, with a breadcrumb and at most one primary action (UXR-GEN-009) | the Inbox is the home view; each view is designed by its area
E7: Inspector | the selected item's status, trace and decisions (SCR-SHELL-04) | read-only; overlays the content between 960 and 1279 points
E8: Agent dock | one tab per agent session of the workspace (SCR-SESS-01) | hidden until a session exists; ⌃` shows or hides; resizable
S1: state compact: width 960 to 1279 points → sidebar and content show; the inspector opens over the content when its toggle or an item's Decide… is used
S2: state narrow: width under 960 points → the sidebar collapses to its toggle in the toolbar; the minimum window is 800 by 560 points (UXR-SHELL-001)
S3: state no workspace: first launch or all workspaces closed → the Welcome window (SCR-SET-01) instead of this window
S4: state refresh failed: a project could not be read → a banner under the toolbar names the failed command with Retry and Show log (DLG-CMN-04); the rest of the window stays usable
S5: state read-only app view: the item belongs to an app that is not installed → the content shows the item read-only with the terminal command that does the work (UC-NAV-11)
I1: entry: opening any app of the suite, or ⌃⌘N for another window (UC-SHELL-01); the window opens on the workspace last used, at the Inbox on first launch and otherwise where it ended (PAT-7)
I2: ⌘R refreshes every project of the workspace; ⌘[ and ⌘] move back and forward through views and items
I3: ⇧⌘I opens the Inbox (SCR-SHELL-06); ⌃` toggles the agent dock; ⌥⌘I toggles the inspector
I4: chips in any content open their item; ⌘-click opens the trace (SCR-TRC-01)
A1: The window's regions are announced as Sidebar, Content, Inspector and Agents; Tab moves between them and ⌃F6 cycles the regions
A2: The toolbar controls are read as "Acting as Product Owner", "Context CallSheet, CallSheet-macOS" and "View Define, 1 of 4"
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Main window — SpecItOut", id: "SCR-SHELL-01", device: .desktop, chrome: "none")

struct AnatomyWindow: View {
  @ViewBuilder var content: some View
  @ViewBuilder var inspector: some View
  @ViewBuilder var terminal: some View
  var body: some View {
    NavigationSplitView {
      WorkspaceSidebar(selection: "Inbox", inbox: 3).id("E1")
    } detail: {
      VStack(alignment: .leading, spacing: 0) {
        Toolbar {
          Text("SpecItOut").font(.headline)
          Button("CallSheet ▸ CallSheet-Definition", systemImage: "folder").id("E2")
          Spacer()
          Picker("View", selection: "Define") { ForEach(["Define", "Specify", "Release", "Trace"]) { v in Text(v) } }.pickerStyle(.segmented).id("E3")
          Spacer()
          Button("Acting as Product Owner", systemImage: "person.crop.circle").id("E4")
          ControlGroup { Button("Search", systemImage: "magnifyingglass"); Button("Inspector", systemImage: "panel.left") }.id("E5")
        }
        HStack(alignment: .top, spacing: 0) {
          VStack(alignment: .leading, spacing: 0) { content }.frame(maxWidth: .infinity, maxHeight: .infinity).id("E6")
          inspector.id("E7")
        }
        .frame(maxHeight: .infinity)
        Divider()
        VStack(alignment: .leading, spacing: 0) { terminal }.frame(height: 170).id("E8")
      }
    }
    .frame(width: 1280, height: 800)
  }
}

AnatomyWindow() content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack { Text("Define").font(.caption).foregroundStyle(.secondary); Text("›").font(.caption); Text("Board").font(.caption); Spacer(); Button("New feature…").buttonStyle(.borderedProminent) }
    HStack(alignment: .top, spacing: 10) {
      VStack(alignment: .leading, spacing: 6) { Text("New").font(.headline); Row("F-14 · Paper call sheets", subtitle: "proposed"); Row("F-15 · Offline mode", subtitle: "proposed") }.frame(width: 220)
      VStack(alignment: .leading, spacing: 6) { Text("Defined").font(.headline); Row("F-12 · Call times per department", subtitle: "defined 2 days ago") }.frame(width: 220)
      VStack(alignment: .leading, spacing: 6) { Text("Designing").font(.headline); Row("F-11 · Crew roster import", subtitle: "design 0.3.1") }.frame(width: 220)
    }
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 8) {
    Text("F-12 · Call times per department").font(.headline)
    HStack { Pill(text: "defined", tint: "#7048e8"); IDChip(id: "F-12") }
    Divider()
    Text("Trace").font(.subheadline)
    HStack { IDChip(id: "UC-DEF-05"); IDChip(id: "R-CAL-004"); IDChip(id: "#41") }
    Divider()
    Text("Decisions").font(.subheadline)
    Text("Approved by ana as Product Owner · 2 days ago").font(.caption)
  }
  .padding(10).frame(width: 300)
} terminal: {
  AgentDock()
}
<!-- file: prose.md -->
The one window every app of the suite uses. The apps differ in their views, never in the sidebar, the toolbar, the inspector or the dock.
