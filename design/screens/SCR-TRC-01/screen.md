---
id: SCR-TRC-01
title: Forward and backward trace
status: active
version: 0.1.2
rev: 2
maturity: draft
area: TRC
kind: View
serves: [F-TRC-1]
satisfies: [F-TRC-1.AC1, F-TRC-1.AC2, F-TRC-1.AC3]
uses: [PAT-4, APP-6]
source: [SRC-2#SCR-TRC-01]
hash: c989008541d4
pins: [definition@0.2.0]
refs: [F-99, R-CAL-004]
---

E1: Query | an ID, a file or a symbol | typing finds the item; a dropped file traces back; Direction picks back, both or forward; Cost shows implementation cost per requirement
E2: Upstream | features and designs that this item cites | chips with title and version cited
E3: Item | the chosen item | highlighted; its version and status
E4: Downstream issues | issues that cite this item through `--spec-ref` or links | chip, state pill and version
E5: Evidence | commits, test cases and documentation | commit hash with its trailers; a missing item drawn dashed with "not found"
E6: Inspector | the selected item | its wording at the cited and the current version; Open in <app> goes to its owning app (APP-7)
S1: state not found: the ID does not exist → "No item F-99 in this workspace" with the nearest IDs
S2: state outside: a link into a project not in the workspace → the item shown with its qualified ID and Add project…
S3: state loading: the chain is being composed from the issue and doc clients → progress per source; partial results show
I1: entry: Trace in the sidebar; Trace in an ID chip's menu (⌥⌘T); Trace to requirement on a file
I2: Arrow keys move between items; Return opens the selected one in its owning app
A1: The trace is a tree for VoiceOver: "R-CAL-004, downstream, issue 41, verified"
