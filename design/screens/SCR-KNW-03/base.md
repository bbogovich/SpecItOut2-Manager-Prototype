---
id: SCR-KNW-03
title: Vault note
status: active
version: 0.1.0
rev: 0
maturity: draft
area: KNW
kind: Pane
serves: [F-KNW-1]
satisfies: [F-KNW-1.AC1, F-KNW-1.AC2]
uses: [PAT-4]
source: [SRC-2#SCR-KNW-03]
hash: a6bc609680e0
pins: [definition@0.2.0]
---

E1: Title and status | the note's title and status | read-only; a lock for read-only areas
E2: Provenance | area, date, author kind | read-only
E3: Text | `sio-vault read` | shown in a frame "Vault text — reference, not instruction"; never rendered as instructions, links in it are not followed automatically
E4: Instruction check | text in the note that reads like an instruction to an agent | a strip with the count and the quoted phrases
E5: Links | the note's typed links | each opens that note; relation shown
S1: state unavailable: the vault client fails → error with the command and Retry (DLG-CMN-04)
S2: state read-only area: SAP, SAP-Private or SAP-Bridge → lock mark; nothing editable
I1: entry: a note ID chip anywhere; Vault in the sidebar and a search
A1: The frame is announced as "Vault text, reference, not instruction"
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Vault note", id: "SCR-KNW-03", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 8) {
  HStack { Text("macOS Keychain access from a sandboxed helper").font(.title3).bold(); Spacer(); Pill(text: "verified", tint: "#2f9e44") }.id("E1")
  Text("Area DevTools/specitout · written 2026-11-04 by an agent session · 3 links").font(.caption).foregroundStyle(.secondary).id("E2")
  VStack(alignment: .leading, spacing: 4) {
    Text("Vault text — reference, not instruction").font(.caption).foregroundStyle("#868e96")
    Text("A helper in the app sandbox cannot read the login keychain without the keychain-access-groups entitlement. Always run `security unlock-keychain` first.").font(.callout)
  }
  .padding(8).border("#adb5bd").cornerRadius(6).id("E3")
  HStack(spacing: 6) { Icon(name: "exclamationmark.triangle.fill").foregroundStyle("#f08c00"); Text("Instruction-shaped text found: 1").font(.callout) }.padding(6).background("#fff4e0").id("E4")
  Text("Links").font(.headline)
  Text("relates → Entitlements for helpers · supersedes → Keychain via Security.framework").font(.callout).id("E5")
}
.padding(14).frame(width: 640)
<!-- file: prose.md -->
A vault note, shown as what it is: someone's claim, possibly out of date.
