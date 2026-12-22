---
id: SCR-REV-01.CR-1
target: SCR-REV-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: 82d0a10eb94f
to: fa8d96940b61
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -2,3 +2,3 @@
 import "sio/shell"
-@Screen(title: "Review: change map — BuildItOut", id: "SCR-REV-01", device: .desktop, chrome: "none")
+@Screen(title: "Review: change map — BuildItOut", id: "SCR-REV-01", device: .desktop, chrome: "macos")
 
@@ -12,3 +12,3 @@
       }
-    }.padding(10).frame(width: 260).id("E1")
+    }.padding(10).frame(width: 260).id("E1").callout(1)
     VStack(alignment: .leading, spacing: 8) {
@@ -19,3 +19,3 @@
         Button("Approve review…").buttonStyle(.borderedProminent)
-      }.id("E5")
+      }.id("E5").callout(5)
       HStack(spacing: 10) {
@@ -24,3 +24,3 @@
         Label("Challenger: 1 finding", systemImage: "exclamationmark.triangle")
-      }.font(.caption).id("E4")
+      }.font(.caption).id("E4").callout(4)
       List {
@@ -35,4 +35,4 @@
           Row("Package.swift", subtitle: "adds target CallSheetCore · build file", detail: "Request correction…")
-        }.id("E3")
-      }.id("E2")
+        }.id("E3").callout(3)
+      }.id("E2").callout(2)
     }.padding(10).frame(maxWidth: .infinity)
```
