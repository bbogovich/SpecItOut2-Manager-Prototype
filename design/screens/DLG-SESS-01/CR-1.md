---
id: DLG-SESS-01.CR-1
target: DLG-SESS-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: aeca3829a791
to: 24b68b9506b7
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -6,10 +6,10 @@
   Text("Start agent session").font(.title3).bold()
-  HStack { Text("Item").frame(width: 110); IDChip(id: "#41"); Text("Add call-time grid to the CallSheet view").font(.callout) }.id("E1")
-  HStack { Text("Skill").frame(width: 110); Picker("Skill", selection: "implement") { Text("implement"); Text("review"); Text("diagnose") }; Text("from the item's stage").font(.caption).foregroundStyle(.secondary) }.id("E2")
-  HStack { Text("Project folder").frame(width: 110); Text("~/Projects/CallSheet/CallSheet-macOS").font(.callout).monospaced() }.id("E3")
-  HStack { Text("Permission mode").frame(width: 110); Picker("Mode", selection: "Ask") { Text("Ask"); Text("Accept edits"); Text("Plan") } }.id("E4")
-  HStack { Text("Model").frame(width: 110); Picker("Model", selection: "sonnet") { Text("sonnet"); Text("opus"); Text("haiku") } }.id("E5")
-  HStack(spacing: 6) { Text("Trust").frame(width: 110); Icon(name: "checkmark.circle.fill").foregroundStyle("#2f9e44"); Text("Folder trusted by Claude · plugin specitout enabled").font(.callout) }.id("E6")
-  Button("Review prompt…", systemImage: "doc.text").id("E7")
-  HStack { Spacer(); Button("Cancel"); Button("Start").buttonStyle(.borderedProminent).id("E8") }
+  HStack { Text("Item").frame(width: 110); IDChip(id: "#41"); Text("Add call-time grid to the CallSheet view").font(.callout) }.id("E1").callout(1)
+  HStack { Text("Skill").frame(width: 110); Picker("Skill", selection: "implement") { Text("implement"); Text("review"); Text("diagnose") }; Text("from the item's stage").font(.caption).foregroundStyle(.secondary) }.id("E2").callout(2)
+  HStack { Text("Project folder").frame(width: 110); Text("~/Projects/CallSheet/CallSheet-macOS").font(.callout).monospaced() }.id("E3").callout(3)
+  HStack { Text("Permission mode").frame(width: 110); Picker("Mode", selection: "Ask") { Text("Ask"); Text("Accept edits"); Text("Plan") } }.id("E4").callout(4)
+  HStack { Text("Model").frame(width: 110); Picker("Model", selection: "sonnet") { Text("sonnet"); Text("opus"); Text("haiku") } }.id("E5").callout(5)
+  HStack(spacing: 6) { Text("Trust").frame(width: 110); Icon(name: "checkmark.circle.fill").foregroundStyle("#2f9e44"); Text("Folder trusted by Claude · plugin specitout enabled").font(.callout) }.id("E6").callout(6)
+  Button("Review prompt…", systemImage: "doc.text").id("E7").callout(7)
+  HStack { Spacer(); Button("Cancel"); Button("Start").buttonStyle(.borderedProminent).id("E8").callout(8) }
 }
```
