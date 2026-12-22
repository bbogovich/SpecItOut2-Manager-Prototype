---
id: DLG-SET-01.CR-3
target: DLG-SET-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: labels shown once; markers on buttons placed above them; widths that fit"
pins: [definition@0.2.0]
from: 738590abcc42
to: 2e766cf9c5b8
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -12,3 +12,3 @@
   Text("4 projects found below this folder. They are listed for you to choose next.").font(.caption).foregroundStyle(.secondary).id("E3").callout(3, alignment: .topTrailing)
-  HStack { Spacer(); Button("Cancel"); Button("Create").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .topTrailing) }
+  HStack { Spacer(); Button("Cancel"); Button("Create").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .top) }
 }
```
