---
id: SCR-DEF-01.CR-2
target: SCR-DEF-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: acd40674c811
to: 0acce36d9e0e
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -27,3 +27,3 @@
       Button("New feature…", systemImage: "plus").buttonStyle(.borderedProminent)
-    }.id("E1").callout(1)
+    }.id("E1").callout(1, alignment: .topTrailing)
     HStack(alignment: .top, spacing: 6) {
@@ -57,4 +57,4 @@
     }
-    .id("E2").callout(2).ref("F-DEF-3.AC1")
-    Text("Status follows the work: a card moves when its issue, queue entry or commit changes, never by dragging.").font(.caption).foregroundStyle(.secondary).id("E3").callout(3).ref("F-DEF-3.AC2")
+    .id("E2").callout(2, alignment: .topTrailing).ref("F-DEF-3.AC1")
+    Text("Status follows the work: a card moves when its issue, queue entry or commit changes, never by dragging.").font(.caption).foregroundStyle(.secondary).id("E3").callout(3, alignment: .topTrailing).ref("F-DEF-3.AC2")
   }
@@ -70,3 +70,3 @@
   }
-  .padding(10).frame(width: 240).id("E4").callout(4)
+  .padding(10).frame(width: 240).id("E4").callout(4, alignment: .topTrailing)
 } terminal: {
```
