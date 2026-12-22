---
id: DLG-SET-02.CR-1
target: DLG-SET-02
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: 712b615aa60d
to: 372dfe64d123
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -26,3 +26,3 @@
   Text("Add projects").font(.title3)
-  HStack { Text("~/Projects").font(.callout); Spacer(); Button("Choose another folder…"); Button("Rescan", systemImage: "arrow.clockwise") }.id("E1")
+  HStack { Text("~/Projects").font(.callout); Spacer(); Button("Choose another folder…"); Button("Rescan", systemImage: "arrow.clockwise") }.id("E1").callout(1)
   Text("Found 5 repositories with .specitout/sdd.json").font(.caption).foregroundStyle(.secondary)
@@ -35,4 +35,3 @@
   }
-  .frame(height: 210)
-  .id("E2")
+  .id("E2").callout(2)
   .ref("F-SET-2.AC2")
@@ -40,5 +39,5 @@
     Text("1 project needs its plugin fixed.").font(.caption).foregroundStyle("#e03131")
-    Button("Fix…").id("E3")
+    Button("Fix…").id("E3").callout(3)
     Spacer()
-    Button("Cancel"); Button("Add 5 projects").buttonStyle(.borderedProminent).id("E4")
+    Button("Cancel"); Button("Add 5 projects").buttonStyle(.borderedProminent).id("E4").callout(4)
   }
```
