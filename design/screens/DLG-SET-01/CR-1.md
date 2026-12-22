---
id: DLG-SET-01.CR-1
target: DLG-SET-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: 3a93153c36b6
to: fc3db0fe59de
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -6,9 +6,9 @@
   Form {
-    TextField("Name", text: "CallSheet").id("E1")
+    TextField("Name", text: "CallSheet").id("E1").callout(1)
     LabeledContent("Projects folder") {
       HStack { Text("~/Projects/CallSheet").font(.callout); Spacer(); Button("Choose…") }
-    }.id("E2")
+    }.id("E2").callout(2)
   }
-  Text("4 projects found below this folder. They are listed for you to choose next.").font(.caption).foregroundStyle(.secondary).id("E3")
-  HStack { Spacer(); Button("Cancel"); Button("Create").buttonStyle(.borderedProminent).id("E4") }
+  Text("4 projects found below this folder. They are listed for you to choose next.").font(.caption).foregroundStyle(.secondary).id("E3").callout(3)
+  HStack { Spacer(); Button("Cancel"); Button("Create").buttonStyle(.borderedProminent).id("E4").callout(4) }
 }
```
