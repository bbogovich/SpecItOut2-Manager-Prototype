---
id: DLG-INIT-03.CR-4
target: DLG-INIT-03
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: labels shown once; markers on buttons placed above them; widths that fit"
pins: [definition@0.2.0]
from: 51d1b081d9e7
to: 4d9c707b74d4
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -17,3 +17,3 @@
   Text("Plan: repository, ShotList-Prototype.docs worktree on branch docs, branch issues, CLAUDE.md, .claude/settings.json enabling vibeitout").font(.caption).foregroundStyle(.secondary).id("E6").callout(6, alignment: .topTrailing).ref("F-INIT-3.AC2")
-  HStack { Spacer(); Button("Cancel"); Button("Create and open in VibeItOut").buttonStyle(.borderedProminent).id("E7").callout(7, alignment: .topTrailing) }
+  HStack { Spacer(); Button("Cancel"); Button("Create and open in VibeItOut").buttonStyle(.borderedProminent).id("E7").callout(7, alignment: .top) }
 }
```
