---
id: DLG-VIBE-03.CR-2
target: DLG-VIBE-03
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: 229fc6cb6a66
to: 3f0de2396545
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -10,6 +10,6 @@
   }
-  .padding(8).border(.separator).cornerRadius(6).id("E1").callout(1)
+  .padding(8).border(.separator).cornerRadius(6).id("E1").callout(1, alignment: .topTrailing)
   Text("or, for code: Sources/ShotList/ShotStore.swift:84-97").font(.caption).foregroundStyle(.secondary)
-  TextField("What do you want?", text: "Show the scene number on the handle too.").frame(height: 70).id("E2").callout(2)
-  HStack { Button("Add another citation"); Spacer(); Button("Cancel"); Button("Send to the chat session").buttonStyle(.borderedProminent).id("E3").callout(3) }
+  TextField("What do you want?", text: "Show the scene number on the handle too.").frame(height: 70).id("E2").callout(2, alignment: .topTrailing)
+  HStack { Button("Add another citation"); Spacer(); Button("Cancel"); Button("Send to the chat session").buttonStyle(.borderedProminent).id("E3").callout(3, alignment: .topTrailing) }
 }
```
