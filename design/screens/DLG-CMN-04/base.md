---
id: DLG-CMN-04
title: Problem and recovery
status: active
version: 0.1.0
rev: 0
maturity: draft
area: CMN
kind: Sheet
serves: [F-GEN-1, F-GEN-2]
satisfies: [F-GEN-2.AC1]
uses: [PAT-5]
source: [SRC-2#DLG-CMN-04, SRC-2#UXR-GEN-012]
hash: e8d2fc2630d1
pins: [definition@0.2.0]
---

E1: What failed | the plain-language action that did not happen, for example "Could not read the issues of CallSheet-macOS" | read-only; the first line is the cause in words
E2: Command | the exact command that failed, its working folder and its exit status | read-only monospaced text; Copy command
E3: Output | the command's last lines of output | collapsed; Show log expands it and offers Reveal in Finder for the full log
E4: Fix setup | the setup step that addresses the cause (missing client, no forge token, plugin not enabled, project not trusted) | opens the setup window on that step (SCR-SET-01); absent when the cause is not setup
E5: Retry | runs the same command again | the primary action; never repeats an action that has an effect without saying so
S1: state retrying: running → the line "Retrying…" with a spinner
S2: state resolved: the retry worked → the sheet closes and the view refreshes
S3: state inline: a failure that affects part of a view → the same content as a banner in that part with Retry and Show log (PAT-5); the sheet is used when the failure blocks the person's action
I1: entry: any failed client call in any app; Fix setup from the setup checklist
I2: Return retries; Esc closes and leaves the banner in place
A1: The sheet is announced as "Problem: could not read issues, command sio issues list"; the output is reachable by keyboard
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Problem and recovery", id: "DLG-CMN-04", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  HStack { Icon("exclamationmark.triangle"); Text("Could not read the issues of CallSheet-macOS").font(.title3) }.id("E1")
  Text("The issue client exited with status 1: no forge token found.").font(.callout)
  VStack(alignment: .leading, spacing: 4) {
    Text("Command").font(.caption).foregroundStyle(.secondary)
    CodeBlock(code: "sio issues list --project CallSheet-macOS --label ready").id("E2")
    Button("Copy command", systemImage: "doc.on.doc")
  }
  DisclosureGroup("Show log") { Terminal(lines: ["error: forge token alias keychain:callsheet not found"]) }.id("E3")
  HStack { Button("Fix setup…").id("E4"); Spacer(); Button("Close"); Button("Retry").buttonStyle(.borderedProminent).id("E5") }
}
.padding(16).frame(width: 520)
<!-- file: prose.md -->
A failure the person can act on: what was tried, in what words and in what command, and the one thing to do next.
