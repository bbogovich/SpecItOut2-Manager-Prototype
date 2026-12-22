---
id: DLG-SHELL-05.CR-2
target: DLG-SHELL-05
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: df45dfca1b66
to: 0001e0ce49a3
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -7,10 +7,10 @@
   Form {
-    Picker("Project", selection: "CallSheet-Spec") { Text("CallSheet-Spec"); Text("CallSheet-macOS") }.id("E1").callout(1)
-    Picker("Type", selection: "Question") { Text("Question"); Text("Defect"); Text("Need") }.id("E2").callout(2)
-    TextField("Title", text: "R-CAL-004 does not say what happens at midnight").id("E3").callout(3)
+    Picker("Project", selection: "CallSheet-Spec") { Text("CallSheet-Spec"); Text("CallSheet-macOS") }.id("E1").callout(1, alignment: .topTrailing)
+    Picker("Type", selection: "Question") { Text("Question"); Text("Defect"); Text("Need") }.id("E2").callout(2, alignment: .topTrailing)
+    TextField("Title", text: "R-CAL-004 does not say what happens at midnight").id("E3").callout(3, alignment: .topTrailing)
     TextEditor(text: "Does a call time after 23:55 round to 00:00 of the next day?")
   }
-  HStack(alignment: .top, spacing: 6) { Icon("doc.text"); Text("\"Call times are rounded to the nearest five minutes.\"  CallSheet-Spec · R-CAL-004").font(.caption) }.id("E4").callout(4)
-  HStack { Text("Intake: an unclear passage belongs to CallSheet-Spec").font(.caption); Spacer(); Button("Check where it belongs") }.id("E5").callout(5)
-  HStack { Spacer(); Button("Cancel"); Button("File").buttonStyle(.borderedProminent).id("E6").callout(6) }
+  HStack(alignment: .top, spacing: 6) { Icon("doc.text"); Text("\"Call times are rounded to the nearest five minutes.\"  CallSheet-Spec · R-CAL-004").font(.caption) }.id("E4").callout(4, alignment: .topTrailing)
+  HStack { Text("Intake: an unclear passage belongs to CallSheet-Spec").font(.caption); Spacer(); Button("Check where it belongs") }.id("E5").callout(5, alignment: .topTrailing)
+  HStack { Spacer(); Button("Cancel"); Button("File").buttonStyle(.borderedProminent).id("E6").callout(6, alignment: .topTrailing) }
 }
```
