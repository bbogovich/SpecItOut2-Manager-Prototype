---
id: DLG-IMPL-01.CR-2
target: DLG-IMPL-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: 4c80cecef57a
to: a0cb3b776788
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -12,3 +12,3 @@
     Checkbox("#58 Export the call sheet to PDF · R-CAL-010 · medium · wave 3 · after #41", isOn: true)
-  }.id("E1").callout(1)
+  }.id("E1").callout(1, alignment: .topTrailing)
   VStack(alignment: .leading, spacing: 4) {
@@ -16,3 +16,3 @@
     Text("None. All four issues cite their requirements, and the dependencies form a chain without a cycle.").font(.callout)
-  }.padding(8).border(.separator).cornerRadius(6).id("E2").callout(2)
+  }.padding(8).border(.separator).cornerRadius(6).id("E2").callout(2, alignment: .topTrailing)
   HStack {
@@ -20,3 +20,3 @@
     Button("Cancel")
-    Button("Accept batch").buttonStyle(.borderedProminent).id("E3").callout(3)
+    Button("Accept batch").buttonStyle(.borderedProminent).id("E3").callout(3, alignment: .topTrailing)
   }
```
