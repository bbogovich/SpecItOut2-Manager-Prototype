---
id: SCR-SHELL-04.CR-3
target: SCR-SHELL-04
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: labels shown once; markers on buttons placed above them; widths that fit"
pins: [definition@0.2.0]
from: de9e114f9650
to: 3f67797dd376
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -26,3 +26,3 @@
   }.id("E4").callout(4, alignment: .topTrailing)
-  Button("Decide…  ⌘↩").buttonStyle(.borderedProminent).id("E5").callout(5, alignment: .topTrailing)
+  Button("Decide…  ⌘↩").buttonStyle(.borderedProminent).id("E5").callout(5, alignment: .top)
 }
```
