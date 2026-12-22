---
id: DLG-DOC-01.CR-1
target: DLG-DOC-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: 98e735f6c39e
to: c504c56761fa
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -9,7 +9,7 @@
     Text("“Changing a call time notifies every member of the department within one minute.”").font(.callout).padding(8).background("#fff4e0").cornerRadius(6)
-  }.id("E1")
-  HStack { Text("Kind").frame(width: 90); Picker("Kind", selection: "Change request") { Text("Comment"); Text("Clarification"); Text("Change request"); Text("Page note"); Text("Prompt for an agent") } }.id("E2")
-  HStack { Text("Project").frame(width: 90); Picker("Project", selection: "CallSheet-Spec") { Text("CallSheet-Spec"); Text("CallSheet Definition") } }.id("E3")
-  VStack(alignment: .leading, spacing: 2) { Text("Comment"); TextEditor(text: "Late calls need a 30-minute grace window before members are notified.").frame(height: 80) }.id("E4")
-  HStack { Button("Delete").foregroundStyle("#e03131"); Spacer(); Button("Cancel"); Button("Save draft"); Button("File…").buttonStyle(.borderedProminent).id("E5") }
+  }.id("E1").callout(1)
+  HStack { Text("Kind").frame(width: 90); Picker("Kind", selection: "Change request") { Text("Comment"); Text("Clarification"); Text("Change request"); Text("Page note"); Text("Prompt for an agent") } }.id("E2").callout(2)
+  HStack { Text("Project").frame(width: 90); Picker("Project", selection: "CallSheet-Spec") { Text("CallSheet-Spec"); Text("CallSheet Definition") } }.id("E3").callout(3)
+  VStack(alignment: .leading, spacing: 2) { Text("Comment"); TextEditor(text: "Late calls need a 30-minute grace window before members are notified.").frame(height: 80) }.id("E4").callout(4)
+  HStack { Button("Delete").foregroundStyle("#e03131"); Spacer(); Button("Cancel"); Button("Save draft"); Button("File…").buttonStyle(.borderedProminent).id("E5").callout(5) }
 }
```
