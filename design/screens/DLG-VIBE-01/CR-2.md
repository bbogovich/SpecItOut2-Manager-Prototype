---
id: DLG-VIBE-01.CR-2
target: DLG-VIBE-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: 22cd1b3f6199
to: 6ed5c352b25a
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -11,7 +11,7 @@
   }
-  .padding(8).border(.separator).cornerRadius(6).id("E1").callout(1)
-  RadioGroup("Options offered") { RadioButton("Add a crew list to each shot", selected: true); RadioButton("Filter on the department name") }.id("E2").callout(2)
-  TextField("Add detail", text: "Crew is a list of handles, shown as chips.").id("E3").callout(3)
+  .padding(8).border(.separator).cornerRadius(6).id("E1").callout(1, alignment: .topTrailing)
+  RadioGroup("Options offered") { RadioButton("Add a crew list to each shot", selected: true); RadioButton("Filter on the department name") }.id("E2").callout(2, alignment: .topTrailing)
+  TextField("Add detail", text: "Crew is a list of handles, shown as chips.").id("E3").callout(3, alignment: .topTrailing)
   Text("Waiting behind it: #45 Crew call list").font(.caption).foregroundStyle(.secondary)
-  HStack { Button("Open R-SHOT-009"); Spacer(); Button("Cancel"); Button("Answer and re-queue").buttonStyle(.borderedProminent).id("E4").callout(4) }
+  HStack { Button("Open R-SHOT-009"); Spacer(); Button("Cancel"); Button("Answer and re-queue").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .topTrailing) }
 }
```
