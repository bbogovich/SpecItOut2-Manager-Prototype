---
id: DLG-IMPL-02.CR-2
target: DLG-IMPL-02
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: 4c9c592f0876
to: 2791235f80f6
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -10,9 +10,9 @@
     HStack { IDChip(id: "R-CAL-007"); IDChip(id: "R-CAL-004") }
-  }.padding(8).border(.separator).cornerRadius(6).id("E1").callout(1)
+  }.padding(8).border(.separator).cornerRadius(6).id("E1").callout(1, alignment: .topTrailing)
   DisclosureGroup("Issue context") {
     Text("Departments without a call time. Spec references: R-CAL-007 at spec 1.2.0.").font(.caption)
-  }.id("E2").callout(2)
+  }.id("E2").callout(2, alignment: .topTrailing)
   VStack(alignment: .leading, spacing: 4) {
     Text("Your answer").font(.subheadline)
-    TextField("Answer", text: "Show a blank cell and a warning icon. Saving is allowed; the call sheet export lists the department as 'to be set'.").frame(height: 70).id("E3").callout(3)
+    TextField("Answer", text: "Show a blank cell and a warning icon. Saving is allowed; the call sheet export lists the department as 'to be set'.").frame(height: 70).id("E3").callout(3, alignment: .topTrailing)
   }
@@ -22,3 +22,3 @@
     Button("Cancel")
-    Button("Send answer").buttonStyle(.borderedProminent).id("E4").callout(4)
+    Button("Send answer").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .topTrailing)
   }
```
