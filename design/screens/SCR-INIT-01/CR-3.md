---
id: SCR-INIT-01.CR-3
target: SCR-INIT-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: labels shown once; markers on buttons placed above them; widths that fit"
pins: [definition@0.2.0]
from: 7a8f7637e17c
to: 27438d75cecd
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -32,4 +32,4 @@
       LabeledContent("Product") { Text("CallSheet") }
-      LabeledContent("Layout") { Picker("Layout", selection: "federated") { Text("federated") } }
-      LabeledContent("Design tier") { Picker("Design", selection: "yes") { Text("yes") } }
+      LabeledContent("Layout") { Picker("Layout", selection: "federated") { Text("federated") }.labelsHidden() }
+      LabeledContent("Design tier") { Picker("Design", selection: "yes") { Text("yes") }.labelsHidden() }
       LabeledContent("Implementation") { Text("app · swift · macos · template swift-app") }
@@ -49,4 +49,4 @@
       Spacer()
-      Button("Back").id("E4").callout(4, alignment: .topTrailing)
-      Button("Confirm and apply…").buttonStyle(.borderedProminent).id("E5").callout(5, alignment: .topTrailing).ref("F-INIT-1.AC1")
+      Button("Back").id("E4").callout(4, alignment: .top)
+      Button("Confirm and apply…").buttonStyle(.borderedProminent).id("E5").callout(5, alignment: .top).ref("F-INIT-1.AC1")
     }
```
