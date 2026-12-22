---
id: DLG-TEST-01.CR-1
target: DLG-TEST-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: d4da92e41376
to: 9fd8c206d0eb
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -9,3 +9,3 @@
     Picker("Priority", selection: "high") { Text("critical"); Text("high"); Text("medium"); Text("low") }
-  }.id("E1")
+  }.id("E1").callout(1)
   VStack(alignment: .leading, spacing: 4) {
@@ -14,3 +14,3 @@
     Text("Expected: Camera 07:30, Grip 09:00.   Observed: Grip shows 09:00, Camera is blank.").font(.caption)
-  }.padding(8).border(.separator).cornerRadius(6).id("E2")
+  }.padding(8).border(.separator).cornerRadius(6).id("E2").callout(2)
   HStack(spacing: 6) {
@@ -18,3 +18,3 @@
     IDChip(id: "V-7"); IDChip(id: "F-12"); IDChip(id: "R-CAL-004"); IDChip(id: "TC-CAL-004.2"); Text("build 0.9.2").font(.caption)
-  }.id("E3")
+  }.id("E3").callout(3)
   VStack(alignment: .leading, spacing: 4) {
@@ -22,3 +22,3 @@
     Checkbox("run-0412.log · 4 KB", isOn: true)
-  }.id("E4")
+  }.id("E4").callout(4)
   HStack {
@@ -27,3 +27,3 @@
     Button("Cancel")
-    Button("File bug").buttonStyle(.borderedProminent).id("E5")
+    Button("File bug").buttonStyle(.borderedProminent).id("E5").callout(5)
   }
```
