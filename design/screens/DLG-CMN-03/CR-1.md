---
id: DLG-CMN-03.CR-1
target: DLG-CMN-03
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: 5e37f2fd7844
to: 13b362a89380
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -5,3 +5,3 @@
 VStack(alignment: .leading, spacing: 10) {
-  HStack { Text("Withdraw").font(.title3); IDChip(id: "F-14"); Text("Paper call sheets").font(.headline) }.id("E1")
+  HStack { Text("Withdraw").font(.title3); IDChip(id: "F-14"); Text("Paper call sheets").font(.headline) }.id("E1").callout(1)
   VStack(alignment: .leading, spacing: 3) {
@@ -11,5 +11,5 @@
     Text("This cannot be undone; a new feature would have to be filed.").font(.caption).foregroundStyle("#e03131")
-  }.id("E2")
-  TextEditor(text: "Reason (required)").frame(height: 48).id("E3")
-  HStack { Spacer(); Button("Cancel").id("E5"); Button("Withdraw F-14").foregroundStyle("#e03131").id("E4") }
+  }.id("E2").callout(2)
+  TextEditor(text: "Reason (required)").frame(height: 48).id("E3").callout(3)
+  HStack { Spacer(); Button("Cancel").id("E5").callout(5); Button("Withdraw F-14").foregroundStyle("#e03131").id("E4").callout(4) }
 }
```
