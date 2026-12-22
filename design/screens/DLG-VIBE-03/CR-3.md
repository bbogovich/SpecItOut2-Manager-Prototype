---
id: DLG-VIBE-03.CR-3
target: DLG-VIBE-03
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: labels shown once; markers on buttons placed above them; widths that fit"
pins: [definition@0.2.0]
from: 3f0de2396545
to: c5ebd25ef68b
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -13,3 +13,3 @@
   TextField("What do you want?", text: "Show the scene number on the handle too.").frame(height: 70).id("E2").callout(2, alignment: .topTrailing)
-  HStack { Button("Add another citation"); Spacer(); Button("Cancel"); Button("Send to the chat session").buttonStyle(.borderedProminent).id("E3").callout(3, alignment: .topTrailing) }
+  HStack { Button("Add another citation"); Spacer(); Button("Cancel"); Button("Send to the chat session").buttonStyle(.borderedProminent).id("E3").callout(3, alignment: .top) }
 }
```
