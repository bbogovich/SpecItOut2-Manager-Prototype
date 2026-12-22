---
id: DLG-SET-01.CR-2
target: DLG-SET-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: fc3db0fe59de
to: 738590abcc42
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -6,9 +6,9 @@
   Form {
-    TextField("Name", text: "CallSheet").id("E1").callout(1)
+    TextField("Name", text: "CallSheet").id("E1").callout(1, alignment: .topTrailing)
     LabeledContent("Projects folder") {
       HStack { Text("~/Projects/CallSheet").font(.callout); Spacer(); Button("Choose…") }
-    }.id("E2").callout(2)
+    }.id("E2").callout(2, alignment: .topTrailing)
   }
-  Text("4 projects found below this folder. They are listed for you to choose next.").font(.caption).foregroundStyle(.secondary).id("E3").callout(3)
-  HStack { Spacer(); Button("Cancel"); Button("Create").buttonStyle(.borderedProminent).id("E4").callout(4) }
+  Text("4 projects found below this folder. They are listed for you to choose next.").font(.caption).foregroundStyle(.secondary).id("E3").callout(3, alignment: .topTrailing)
+  HStack { Spacer(); Button("Cancel"); Button("Create").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .topTrailing) }
 }
```
