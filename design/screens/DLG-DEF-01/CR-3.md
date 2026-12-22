---
id: DLG-DEF-01.CR-3
target: DLG-DEF-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: labels shown once; markers on buttons placed above them; widths that fit"
pins: [definition@0.2.0]
from: ee574790842b
to: 7fe0f07d15fa
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -13,3 +13,3 @@
   Text("An agent drafts criteria, use cases and personas from the brief. Nothing is approved until you decide it.").font(.caption).foregroundStyle(.secondary)
-  HStack { Spacer(); Button("Cancel"); Button("File feature").buttonStyle(.borderedProminent).id("E5").callout(5, alignment: .topTrailing) }
+  HStack { Spacer(); Button("Cancel"); Button("File feature").buttonStyle(.borderedProminent).id("E5").callout(5, alignment: .top) }
 }
```
