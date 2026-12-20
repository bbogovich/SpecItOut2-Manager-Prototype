---
id: SCR-REV-03
title: Diff viewer
status: active
version: 0.1.0
rev: 0
maturity: stub
area: REV
kind: Pane
serves: [F-REV-1]
satisfies: [F-REV-1.AC2]
uses: [PAT-3, APP-2]
source: [SRC-2#SCR-REV-03]
hash: 817b1dab3eb3
pins: [definition@0.2.0]
---

E1: Diff | git diff of the selected range | range selector: Since base, Since last review, Since reviewed hash; Open in diff tool
I1: entry: Open diff on any change-map node, file, requirement or issue (UC-REV-12)
