---
id: DLG-SESS-01.CR-3
target: DLG-SESS-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: labels shown once; markers on buttons placed above them; widths that fit"
pins: [definition@0.2.0]
from: b01354db177c
to: a55a783b92bd
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -7,9 +7,9 @@
   HStack { Text("Item").frame(width: 110); IDChip(id: "#41"); Text("Add call-time grid to the CallSheet view").font(.callout) }.id("E1").callout(1, alignment: .topTrailing)
-  HStack { Text("Skill").frame(width: 110); Picker("Skill", selection: "implement") { Text("implement"); Text("review"); Text("diagnose") }; Text("from the item's stage").font(.caption).foregroundStyle(.secondary) }.id("E2").callout(2, alignment: .topTrailing)
+  HStack { Text("Skill").frame(width: 110); Picker("Skill", selection: "implement") { Text("implement"); Text("review"); Text("diagnose") }.labelsHidden(); Text("from the item's stage").font(.caption).foregroundStyle(.secondary) }.id("E2").callout(2, alignment: .topTrailing)
   HStack { Text("Project folder").frame(width: 110); Text("~/Projects/CallSheet/CallSheet-macOS").font(.callout).monospaced() }.id("E3").callout(3, alignment: .topTrailing)
   HStack { Text("Permission mode").frame(width: 110); Picker("Mode", selection: "Ask") { Text("Ask"); Text("Accept edits"); Text("Plan") } }.id("E4").callout(4, alignment: .topTrailing)
-  HStack { Text("Model").frame(width: 110); Picker("Model", selection: "sonnet") { Text("sonnet"); Text("opus"); Text("haiku") } }.id("E5").callout(5, alignment: .topTrailing)
+  HStack { Text("Model").frame(width: 110); Picker("Model", selection: "sonnet") { Text("sonnet"); Text("opus"); Text("haiku") }.labelsHidden() }.id("E5").callout(5, alignment: .topTrailing)
   HStack(spacing: 6) { Text("Trust").frame(width: 110); Icon(name: "checkmark.circle.fill").foregroundStyle("#2f9e44"); Text("Folder trusted by Claude · plugin specitout enabled").font(.callout) }.id("E6").callout(6, alignment: .topTrailing)
-  Button("Review prompt…", systemImage: "doc.text").id("E7").callout(7, alignment: .topTrailing)
-  HStack { Spacer(); Button("Cancel"); Button("Start").buttonStyle(.borderedProminent).id("E8").callout(8, alignment: .topTrailing) }
+  Button("Review prompt…", systemImage: "doc.text").id("E7").callout(7, alignment: .top)
+  HStack { Spacer(); Button("Cancel"); Button("Start").buttonStyle(.borderedProminent).id("E8").callout(8, alignment: .top) }
 }
```
