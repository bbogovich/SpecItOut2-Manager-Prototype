---
id: SCR-TEST-02.CR-2
target: SCR-TEST-02
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: 551bb24e4ead
to: 0e6c65292167
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -9,3 +9,3 @@
       HStack { IDChip(id: "F-12"); IDChip(id: "R-CAL-004"); IDChip(id: "TC-CAL-004.2"); Text("Build 0.9.2 · commit 7c1e90a").font(.caption).foregroundStyle(.secondary) }
-    }.id("E1").callout(1)
+    }.id("E1").callout(1, alignment: .topTrailing)
     VStack(alignment: .leading, spacing: 4) {
@@ -17,3 +17,3 @@
       Checkbox("5  Read the call time of each department")
-    }.id("E2").callout(2)
+    }.id("E2").callout(2, alignment: .topTrailing)
     HStack(alignment: .top, spacing: 12) {
@@ -27,3 +27,3 @@
       }.frame(maxWidth: .infinity)
-    }.id("E3").callout(3)
+    }.id("E3").callout(3, alignment: .topTrailing)
     VStack(alignment: .leading, spacing: 4) {
@@ -32,3 +32,3 @@
       Text("Drop files here or paste a screenshot").font(.caption).foregroundStyle(.secondary).padding(8).border(.separator).cornerRadius(6)
-    }.id("E4").callout(4)
+    }.id("E4").callout(4, alignment: .topTrailing)
     HStack(spacing: 8) {
@@ -39,3 +39,3 @@
       Button("Run with agent", systemImage: "sparkles")
-    }.id("E5").callout(5)
+    }.id("E5").callout(5, alignment: .topTrailing)
   }.padding(14)
```
