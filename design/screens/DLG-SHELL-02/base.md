---
id: DLG-SHELL-02
title: Acting as menu
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SHELL
kind: Popover
serves: [F-NAV-1]
satisfies: [F-NAV-1.AC6]
uses: [APP-8, PAT-1]
source: [SRC-2#DLG-SHELL-02, SRC-2#UC-NAV-01]
hash: 4a0d2b400b97
pins: [definition@0.2.0]
---

E1: Roles | the roles the person holds in this project (from the project's roles), each with the number of decisions waiting on it | a checked list; choosing one makes it the acting role of this window
E2: All my roles | an entry that lists decisions of every held role in the Inbox, each row naming its role | the acting role stays the last chosen one for decisions it did not own
E3: Role note | one line saying what the role owns (for example the Define gate and acceptance) and what the window will change | read-only
S1: state one role: the person holds one role → there is no menu; the toolbar shows the role as text
S2: state unreadable: roles cannot be read → the last known roles and a line naming the failed command (DLG-CMN-04)
I1: entry: the toolbar's Acting as control (SCR-SHELL-01), or Go ▸ Acting as (⌥⌘R)
I2: ↑ and ↓ and Return choose; Esc closes; the window then opens the role's default place (APP-8)
A1: Each entry is read as "Product Owner, 3 decisions waiting, current"
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Acting as", id: "DLG-SHELL-02", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 8) {
  Text("Acting as in CallSheet-Definition").font(.caption).foregroundStyle(.secondary)
  List {
    Row("✓ Product Owner", subtitle: "Define gate, acceptance, go or no-go", detail: "3").selected()
    Row("Reviewer", subtitle: "Review gate", detail: "1")
    Row("Spec Maintainer", subtitle: "Specify", detail: "0")
  }.id("E1")
  Divider()
  Row("All my roles", subtitle: "4 decisions, each marked with its role").id("E2")
  Text("Changing the role changes the Inbox, the default view and the decision controls. Your decisions are recorded in this role.").font(.caption).foregroundStyle(.secondary).id("E3")
}
.padding(12).frame(width: 380)
<!-- file: prose.md -->
The role is a focus, not a permission: the person can only choose roles they hold, and what they decide is recorded in that role.
