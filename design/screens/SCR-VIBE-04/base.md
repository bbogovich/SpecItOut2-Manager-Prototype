---
id: SCR-VIBE-04
title: Health and audit
status: active
version: 0.1.0
rev: 0
maturity: draft
area: VIBE
kind: View
serves: [F-VIBE-3, F-VIBE-6]
satisfies: [F-VIBE-3.AC7, F-VIBE-6.AC1]
uses: [APP-3, ST-7]
source: [SRC-4#16, SRC-4#vibe-audit]
hash: 86ee4054163b
pins: [definition@0.2.0]
---

E1: Status | overall status, code status and audit due with the count since the last audit | read-only; Run tests updates it
E2: Hot spots | files changed in most recent issues | click opens the file in a code view; no edit action
E3: Run audit | the audit that would run and the refactors it would queue | starts the audit session; disabled while the run is playing a feature
E4: Advice | the health check's advice | read-only
S1: state red: code status red → banner "Features are held back" with Continue anyway and the refactor issues that would clear it
S2: state frozen: graduated → the health snapshot taken at freezing, read-only
I1: entry: ⌘4, or the health chip in the Run view
I2: Graduate… opens the wizard (DLG-VIBE-02)
A1: Status colours are also written as words
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Health and audit", id: "SCR-VIBE-04", device: .desktop, chrome: "none")

SIOWindow(app: "VibeItOut", context: "ShotList-Prototype", views: ["Prompt", "Run", "Site", "Health"], view: "Health", role: "Prototyper", selection: "ShotList-Prototype", inbox: 1) content: {
  VStack(alignment: .leading, spacing: 10) {
    Text("Health").font(.title2)
    HStack(spacing: 12) {
      VStack(alignment: .leading) { Text("Status").font(.caption); Pill(text: "yellow", tint: "#f08c00") }
      VStack(alignment: .leading) { Text("Code").font(.caption); Pill(text: "yellow", tint: "#f08c00") }
      VStack(alignment: .leading) { Text("Audit").font(.caption); Pill(text: "due · 11 since audit", tint: "#e03131") }
      Spacer()
      Button("Run tests", systemImage: "checkmark.seal")
    }
    .id("E1")
    VStack(alignment: .leading, spacing: 4) {
      Text("Files changed most often").font(.headline)
      List {
        Row("Sources/ShotList/ShotStore.swift", subtitle: "9 of the last 11 issues")
        Row("Sources/ShotList/ListView.swift", subtitle: "6 of the last 11 issues")
      }
    }
    .id("E2")
    HStack(spacing: 8) {
      Button("Run audit", systemImage: "magnifyingglass").buttonStyle(.borderedProminent).id("E3")
      Text("Files an audit issue, corrects documents, queues refactors.").font(.caption).foregroundStyle(.secondary)
      Spacer()
      Button("Graduate…", systemImage: "flag")
    }
    Spacer()
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Advice").font(.headline)
    Text("Code is yellow: two files change in most issues. An audit is due; refactor issues will be queued at high priority.").font(.caption)
  }
  .padding(10).frame(width: 260).id("E4")
} terminal: {
  AgentDock(tabs: ["Chat · vibe-change", "Audit"], lines: ["⏺ vio health", "  status: yellow · code_status: yellow · audit_due: true · since_audit: 11"])
}
<!-- file: prose.md -->
Health, code status, audit due and churn hot spots, with Run audit.
