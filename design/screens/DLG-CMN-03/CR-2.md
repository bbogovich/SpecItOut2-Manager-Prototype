---
id: DLG-CMN-03.CR-2
target: DLG-CMN-03
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: 13b362a89380
to: 068c00e7d14f
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -5,3 +5,3 @@
 VStack(alignment: .leading, spacing: 10) {
-  HStack { Text("Withdraw").font(.title3); IDChip(id: "F-14"); Text("Paper call sheets").font(.headline) }.id("E1").callout(1)
+  HStack { Text("Withdraw").font(.title3); IDChip(id: "F-14"); Text("Paper call sheets").font(.headline) }.id("E1").callout(1, alignment: .topTrailing)
   VStack(alignment: .leading, spacing: 3) {
@@ -11,5 +11,5 @@
     Text("This cannot be undone; a new feature would have to be filed.").font(.caption).foregroundStyle("#e03131")
-  }.id("E2").callout(2)
-  TextEditor(text: "Reason (required)").frame(height: 48).id("E3").callout(3)
-  HStack { Spacer(); Button("Cancel").id("E5").callout(5); Button("Withdraw F-14").foregroundStyle("#e03131").id("E4").callout(4) }
+  }.id("E2").callout(2, alignment: .topTrailing)
+  TextEditor(text: "Reason (required)").frame(height: 48).id("E3").callout(3, alignment: .topTrailing)
+  HStack { Spacer(); Button("Cancel").id("E5").callout(5, alignment: .topTrailing); Button("Withdraw F-14").foregroundStyle("#e03131").id("E4").callout(4, alignment: .topTrailing) }
 }
```
