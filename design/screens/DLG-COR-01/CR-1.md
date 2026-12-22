---
id: DLG-COR-01.CR-1
target: DLG-COR-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: f75353f7839f
to: ac790f8e8ebe
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -15,3 +15,3 @@
     }
-  }.id("E1")
+  }.id("E1").callout(1)
   VStack(alignment: .leading, spacing: 4) {
@@ -19,3 +19,3 @@
     TextField("Analysis", text: "CallTimeGrid.rowFor(department:) drops a nil call time when the show is decoded; R-CAL-004 requires a call time to survive reopening.").frame(height: 64)
-  }.id("E2")
+  }.id("E2").callout(2)
   VStack(alignment: .leading, spacing: 4) {
@@ -23,3 +23,3 @@
     HStack { IDChip(id: "R-CAL-004"); IDChip(id: "TC-CAL-004.2"); Button("Add…") }
-  }.id("E3")
+  }.id("E3").callout(3)
   HStack {
@@ -27,3 +27,3 @@
     Button("Cancel")
-    Button("Record diagnosis").buttonStyle(.borderedProminent).id("E4")
+    Button("Record diagnosis").buttonStyle(.borderedProminent).id("E4").callout(4)
   }
```
