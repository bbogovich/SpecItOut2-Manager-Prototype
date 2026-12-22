---
id: SCR-TRC-02.CR-1
target: SCR-TRC-02
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: 859a8489bb11
to: 8a8e8beb3926
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -2,3 +2,3 @@
 import "sio/shell"
-@Screen(title: "Gaps and suspects — SpecItOut", id: "SCR-TRC-02", device: .desktop, chrome: "none")
+@Screen(title: "Gaps and suspects — SpecItOut", id: "SCR-TRC-02", device: .desktop, chrome: "macos")
 
@@ -6,3 +6,3 @@
   VStack(alignment: .leading, spacing: 8) {
-    HStack { Text("Gaps and suspects").font(.title2); Spacer(); Picker("Show", selection: "Suspects") { Text("Suspects (2)"); Text("Gaps (5)") }.pickerStyle(.segmented) }.id("E1")
+    HStack { Text("Gaps and suspects").font(.title2); Spacer(); Picker("Show", selection: "Suspects") { Text("Suspects (2)"); Text("Gaps (5)") }.pickerStyle(.segmented) }.id("E1").callout(1)
     List {
@@ -11,3 +11,3 @@
     }
-    .id("E2")
+    .id("E2").callout(2)
     Text("Gaps").font(.headline)
@@ -17,3 +17,3 @@
     }
-    .id("E3")
+    .id("E3").callout(3)
   }
@@ -22,3 +22,3 @@
   VStack(alignment: .leading, spacing: 6) { Text("Upstream change").font(.headline); IDChip(id: "F-12"); Text("AC2 changed: 1 minute → 30 seconds").font(.callout); Text("UC-DEF-05 cites F-12.AC2").font(.caption).foregroundStyle(.secondary); HStack { Button("Confirm…").buttonStyle(.borderedProminent); Button("Revise…") } }
-  .padding(10).frame(width: 300).id("E4")
+  .padding(10).frame(width: 300).id("E4").callout(4)
 } terminal: {
```
