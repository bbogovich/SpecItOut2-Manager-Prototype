---
id: SCR-SET-01
title: Welcome and setup checklist
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SET
kind: Window
serves: [F-SET-1]
satisfies: [F-SET-1.AC1, F-SET-1.AC2, F-SET-1.AC3, F-SET-1.AC4, F-SET-1.AC5]
source: [SRC-2#SCR-SET-01]
hash: d77a21581aa7
pins: [definition@0.2.0]
---

E1: Prerequisite list | git, agent CLI, python, SpecItOut, SIO-Vault and VibeItOut plugins, the vault, plugin scope; state, version and purpose from the version commands and `sio env` | one row each with a state pill (ok, outdated, missing, not set); a row that is not ok has a Fix… button; rows can be expanded to show the command that checked them
E2: Fix panel | the exact command or settings change that fixes the selected row | shows where it runs; Run executes it and streams the output; Cancel closes the panel; nothing runs before Run
E3: Check again | all checks | repeats every check; also runs on its own after each fix
E4: Continue | the workspace step | enabled when no required row is open; names what is unavailable when rows are left open
S1: state checking: checks are running → rows show a spinner; the buttons wait
S2: state fix running: a command is running → the row shows its output and Cancel; other Fix buttons are disabled
S3: state failed: a command failed → the row stays red with the failing command, its output, Retry and Show log (PAT-5, DLG-CMN-04)
S4: state all ok: every row is ok → the window says 'The suite is ready' and Continue is the default button
I1: entry: first launch of any app of the suite when no workspace exists; Help > Setup checklist later; the window is its own window, not part of a workspace
I2: Return presses the default button; Esc closes the window if every required row is ok, otherwise asks first
I3: Continue opens the Workspace manager with New workspace open (SCR-SET-02, DLG-SET-01)
A1: A row is read as 'SIO-Vault plugin, missing, Fix available'; Fix buttons are reachable by Tab; state is never conveyed by colour alone
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Welcome and setup checklist", id: "SCR-SET-01", device: .fit, chrome: "none")

struct PrereqRow: View {
  var name: String
  var detail: String
  var state: String
  var tint: String = "#2f9e44"
  var fix: String = ""
  var body: some View {
    HStack(spacing: 10) {
      Circle().fill(tint).frame(width: 10, height: 10)
      VStack(alignment: .leading, spacing: 1) {
        Text(name).font(.callout)
        Text(detail).font(.caption).foregroundStyle(.secondary)
      }
      Spacer()
      Pill(text: state, tint: tint)
      if fix != "" { Button(fix) }
    }
    .padding(.vertical, 4)
  }
}

VStack(alignment: .leading, spacing: 12) {
  HStack(spacing: 10) {
    Icon("shippingbox").font(.largeTitle)
    VStack(alignment: .leading, spacing: 2) {
      Text("Welcome to SpecItOut").font(.title2)
      Text("The suite needs these tools on this Mac. Fix what is missing, then continue.").font(.callout).foregroundStyle(.secondary)
    }
  }
  List {
    PrereqRow(name: "git 2.45", detail: "Repositories, branches and worktrees", state: "ok")
    PrereqRow(name: "Claude Code 2.4", detail: "The agent CLI that runs agent sessions", state: "ok")
    PrereqRow(name: "python 3.12", detail: "The plugin clients run on it", state: "ok")
    PrereqRow(name: "SpecItOut plugin 1.39", detail: "sio, sio-docs, sio-cost, sio-delegate, sio-policy", state: "ok")
    PrereqRow(name: "SIO-Vault plugin", detail: "sio-vault: the knowledge vault", state: "missing", tint: "#e03131", fix: "Fix…")
    PrereqRow(name: "VibeItOut plugin 0.8", detail: "vio, vio-docs: prototypes", state: "outdated", tint: "#f08c00", fix: "Fix…")
    PrereqRow(name: "Vault", detail: "~/.claude/specitout.json names no vault", state: "not set", tint: "#f08c00", fix: "Fix…")
    PrereqRow(name: "Plugin scope", detail: "No plugin is enabled at user level", state: "ok")
  }
  .frame(height: 300)
  .id("E1")
  .ref("F-SET-1.AC1")
  VStack(alignment: .leading, spacing: 4) {
    Text("Fix SIO-Vault plugin").font(.headline)
    CodeBlock("claude plugin install sio-vault@specitout-plugins")
    HStack { Text("Runs on this Mac, in ~/.specitout. Nothing runs until you click Run.").font(.caption).foregroundStyle(.secondary); Spacer(); Button("Cancel"); Button("Run").buttonStyle(.borderedProminent) }
  }
  .padding(8).border(.separator).cornerRadius(6)
  .id("E2")
  .ref("F-SET-1.AC2")
  HStack {
    Button("Check again", systemImage: "arrow.clockwise").id("E3")
    Text("5 of 8 ok · vault functions are unavailable until the vault is set").font(.caption).foregroundStyle(.secondary)
    Spacer()
    Button("Continue").buttonStyle(.borderedProminent).id("E4")
  }
}
.padding(16)
.frame(width: 720)
<!-- file: prose.md -->
A window of its own that opens before any workspace, because nothing else works until the tools are in place. Each prerequisite is one row; the fix for a row is shown as the exact command and runs only when the person clicks Run.
