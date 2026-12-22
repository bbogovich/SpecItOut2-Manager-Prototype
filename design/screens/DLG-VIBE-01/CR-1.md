---
id: DLG-VIBE-01.CR-1
target: DLG-VIBE-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: 51a9ae2601cd
to: 22cd1b3f6199
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -11,7 +11,7 @@
   }
-  .padding(8).border(.separator).cornerRadius(6).id("E1")
-  RadioGroup("Options offered") { RadioButton("Add a crew list to each shot", selected: true); RadioButton("Filter on the department name") }.id("E2")
-  TextField("Add detail", text: "Crew is a list of handles, shown as chips.").id("E3")
+  .padding(8).border(.separator).cornerRadius(6).id("E1").callout(1)
+  RadioGroup("Options offered") { RadioButton("Add a crew list to each shot", selected: true); RadioButton("Filter on the department name") }.id("E2").callout(2)
+  TextField("Add detail", text: "Crew is a list of handles, shown as chips.").id("E3").callout(3)
   Text("Waiting behind it: #45 Crew call list").font(.caption).foregroundStyle(.secondary)
-  HStack { Button("Open R-SHOT-009"); Spacer(); Button("Cancel"); Button("Answer and re-queue").buttonStyle(.borderedProminent).id("E4") }
+  HStack { Button("Open R-SHOT-009"); Spacer(); Button("Cancel"); Button("Answer and re-queue").buttonStyle(.borderedProminent).id("E4").callout(4) }
 }
```
