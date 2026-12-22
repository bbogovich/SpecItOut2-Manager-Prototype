---
id: DLG-CMN-03.CR-3
target: DLG-CMN-03
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: labels shown once; markers on buttons placed above them; widths that fit"
pins: [definition@0.2.0]
from: 068c00e7d14f
to: 3003a095a372
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -13,3 +13,3 @@
   TextEditor(text: "Reason (required)").frame(height: 48).id("E3").callout(3, alignment: .topTrailing)
-  HStack { Spacer(); Button("Cancel").id("E5").callout(5, alignment: .topTrailing); Button("Withdraw F-14").foregroundStyle("#e03131").id("E4").callout(4, alignment: .topTrailing) }
+  HStack { Spacer(); Button("Cancel").id("E5").callout(5, alignment: .top); Button("Withdraw F-14").foregroundStyle("#e03131").id("E4").callout(4, alignment: .top) }
 }
```
