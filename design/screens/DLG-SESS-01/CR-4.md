---
id: DLG-SESS-01.CR-4
target: DLG-SESS-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: picker labels shown once"
pins: [definition@0.2.0]
from: a55a783b92bd
to: 11a44a1bce33
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -9,3 +9,3 @@
   HStack { Text("Project folder").frame(width: 110); Text("~/Projects/CallSheet/CallSheet-macOS").font(.callout).monospaced() }.id("E3").callout(3, alignment: .topTrailing)
-  HStack { Text("Permission mode").frame(width: 110); Picker("Mode", selection: "Ask") { Text("Ask"); Text("Accept edits"); Text("Plan") } }.id("E4").callout(4, alignment: .topTrailing)
+  HStack { Text("Permission mode").frame(width: 110); Picker("Mode", selection: "Ask") { Text("Ask"); Text("Accept edits"); Text("Plan") }.labelsHidden() }.id("E4").callout(4, alignment: .topTrailing)
   HStack { Text("Model").frame(width: 110); Picker("Model", selection: "sonnet") { Text("sonnet"); Text("opus"); Text("haiku") }.labelsHidden() }.id("E5").callout(5, alignment: .topTrailing)
```
