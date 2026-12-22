---
id: SCR-DEF-01.CR-1
target: SCR-DEF-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: b4f2926d105d
to: acd40674c811
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -2,3 +2,3 @@
 import "sio/shell"
-@Screen(title: "Feature board — SpecItOut", id: "SCR-DEF-01", device: .desktop, chrome: "none")
+@Screen(title: "Feature board — SpecItOut", id: "SCR-DEF-01", device: .desktop, chrome: "macos")
 
@@ -27,3 +27,3 @@
       Button("New feature…", systemImage: "plus").buttonStyle(.borderedProminent)
-    }.id("E1")
+    }.id("E1").callout(1)
     HStack(alignment: .top, spacing: 6) {
@@ -57,4 +57,4 @@
     }
-    .id("E2").ref("F-DEF-3.AC1")
-    Text("Status follows the work: a card moves when its issue, queue entry or commit changes, never by dragging.").font(.caption).foregroundStyle(.secondary).id("E3").ref("F-DEF-3.AC2")
+    .id("E2").callout(2).ref("F-DEF-3.AC1")
+    Text("Status follows the work: a card moves when its issue, queue entry or commit changes, never by dragging.").font(.caption).foregroundStyle(.secondary).id("E3").callout(3).ref("F-DEF-3.AC2")
   }
@@ -70,3 +70,3 @@
   }
-  .padding(10).frame(width: 240).id("E4")
+  .padding(10).frame(width: 240).id("E4").callout(4)
 } terminal: {
```
