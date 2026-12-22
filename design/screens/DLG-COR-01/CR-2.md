---
id: DLG-COR-01.CR-2
target: DLG-COR-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: ac790f8e8ebe
to: 9d0488bf1050
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -15,3 +15,3 @@
     }
-  }.id("E1").callout(1)
+  }.id("E1").callout(1, alignment: .topTrailing)
   VStack(alignment: .leading, spacing: 4) {
@@ -19,3 +19,3 @@
     TextField("Analysis", text: "CallTimeGrid.rowFor(department:) drops a nil call time when the show is decoded; R-CAL-004 requires a call time to survive reopening.").frame(height: 64)
-  }.id("E2").callout(2)
+  }.id("E2").callout(2, alignment: .topTrailing)
   VStack(alignment: .leading, spacing: 4) {
@@ -23,3 +23,3 @@
     HStack { IDChip(id: "R-CAL-004"); IDChip(id: "TC-CAL-004.2"); Button("Add…") }
-  }.id("E3").callout(3)
+  }.id("E3").callout(3, alignment: .topTrailing)
   HStack {
@@ -27,3 +27,3 @@
     Button("Cancel")
-    Button("Record diagnosis").buttonStyle(.borderedProminent).id("E4").callout(4)
+    Button("Record diagnosis").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .topTrailing)
   }
```
