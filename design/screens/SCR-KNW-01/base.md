---
id: SCR-KNW-01
title: Vault monitor
status: active
version: 0.1.0
rev: 0
maturity: draft
area: KNW
kind: View
serves: [F-KNW-2, F-KNW-3]
satisfies: [F-KNW-2.AC1]
uses: [APP-6]
source: [SRC-8#vault-monitor, SRC-2#SCR-KNW-01]
hash: 4d3787b4fd28
pins: [definition@0.2.0]
---

E1: Summary | `sio-vault stats` for the period | counts of queries, answered, weak matches and useful feedback; the period picker
E2: Query list | the vault's query log | one row per query with command, text, results, top score, time and feedback; selecting opens SCR-KNW-02
E3: Curator | `sio-vault curation` | dangling links, duplicates and contradictions with counts; read-only here
S1: state no vault: `vault` is not configured → "No vault configured" with the setting that names it
S2: state stale: the vault client failed → banner with the command and Retry (DLG-CMN-04)
I1: entry: Vault in the Library of the sidebar (⇧⌘V)
A1: Figures are announced with their labels
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Vault monitor — SpecItOut", id: "SCR-KNW-01", device: .desktop, chrome: "none")

SIOWindow(app: "SpecItOut", views: ["Define", "Specify", "Release", "Trace"], view: "Define", role: "Administrator", selection: "Vault") content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack { Text("Vault").font(.title2); Spacer(); Picker("Period", selection: "7 days") { Text("Today"); Text("7 days"); Text("30 days") }.pickerStyle(.segmented) }
    HStack(spacing: 16) {
      VStack(alignment: .leading) { Text("Queries").font(.caption).foregroundStyle(.secondary); Text("412").font(.title2) }
      VStack(alignment: .leading) { Text("Answered").font(.caption).foregroundStyle(.secondary); Text("86%").font(.title2) }
      VStack(alignment: .leading) { Text("Weak matches").font(.caption).foregroundStyle(.secondary); Text("31").font(.title2) }
      VStack(alignment: .leading) { Text("Useful feedback").font(.caption).foregroundStyle(.secondary); Text("74%").font(.title2) }
    }
    .padding(8).border(.separator).id("E1")
    Text("Queries").font(.headline)
    List {
      Row("context “call time notification”", subtitle: "7 results · top score 0.82 · 14:02", detail: "useful").selected()
      Row("search “keychain token”", subtitle: "1 result · top score 0.31 · 11:40", detail: "weak")
    }
    .id("E2")
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) { Text("Curator").font(.headline); Text("3 dangling links · 2 duplicates").font(.callout); Text("Vault text is reference data.").font(.caption).foregroundStyle(.secondary) }
  .padding(10).frame(width: 280).id("E3")
} terminal: {
  AgentDock()
}
<!-- file: prose.md -->
How the vault is used and whether it helps, read from its own log. Vault text shown here is reference data (UXR-KNW-001).
