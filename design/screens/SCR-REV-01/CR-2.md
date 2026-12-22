---
id: SCR-REV-01.CR-2
target: SCR-REV-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: fa8d96940b61
to: 921d9b21882e
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -12,3 +12,3 @@
       }
-    }.padding(10).frame(width: 260).id("E1").callout(1)
+    }.padding(10).frame(width: 260).id("E1").callout(1, alignment: .topTrailing)
     VStack(alignment: .leading, spacing: 8) {
@@ -19,3 +19,3 @@
         Button("Approve review…").buttonStyle(.borderedProminent)
-      }.id("E5").callout(5)
+      }.id("E5").callout(5, alignment: .topTrailing)
       HStack(spacing: 10) {
@@ -24,3 +24,3 @@
         Label("Challenger: 1 finding", systemImage: "exclamationmark.triangle")
-      }.font(.caption).id("E4").callout(4)
+      }.font(.caption).id("E4").callout(4, alignment: .topTrailing)
       List {
@@ -35,4 +35,4 @@
           Row("Package.swift", subtitle: "adds target CallSheetCore · build file", detail: "Request correction…")
-        }.id("E3").callout(3)
-      }.id("E2").callout(2)
+        }.id("E3").callout(3, alignment: .topTrailing)
+      }.id("E2").callout(2, alignment: .topTrailing)
     }.padding(10).frame(maxWidth: .infinity)
```
