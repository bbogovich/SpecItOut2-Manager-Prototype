---
id: DLG-SET-02.CR-2
target: DLG-SET-02
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: 372dfe64d123
to: 893718ed98ce
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -26,3 +26,3 @@
   Text("Add projects").font(.title3)
-  HStack { Text("~/Projects").font(.callout); Spacer(); Button("Choose another folder…"); Button("Rescan", systemImage: "arrow.clockwise") }.id("E1").callout(1)
+  HStack { Text("~/Projects").font(.callout); Spacer(); Button("Choose another folder…"); Button("Rescan", systemImage: "arrow.clockwise") }.id("E1").callout(1, alignment: .topTrailing)
   Text("Found 5 repositories with .specitout/sdd.json").font(.caption).foregroundStyle(.secondary)
@@ -35,3 +35,3 @@
   }
-  .id("E2").callout(2)
+  .id("E2").callout(2, alignment: .topTrailing)
   .ref("F-SET-2.AC2")
@@ -39,5 +39,5 @@
     Text("1 project needs its plugin fixed.").font(.caption).foregroundStyle("#e03131")
-    Button("Fix…").id("E3").callout(3)
+    Button("Fix…").id("E3").callout(3, alignment: .topTrailing)
     Spacer()
-    Button("Cancel"); Button("Add 5 projects").buttonStyle(.borderedProminent).id("E4").callout(4)
+    Button("Cancel"); Button("Add 5 projects").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .topTrailing)
   }
```
