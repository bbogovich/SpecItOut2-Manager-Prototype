---
id: SCR-SHELL-06.CR-3
target: SCR-SHELL-06
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: labels shown once; markers on buttons placed above them; widths that fit"
pins: [definition@0.2.0]
from: 67df8d9dce96
to: 2985b0abcb01
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -27,3 +27,3 @@
     Button("Diff against 0.4.0  ⌘D")
-    Button("Decide…  ⌘↩").buttonStyle(.borderedProminent).id("E6").callout(6, alignment: .topTrailing)
+    Button("Decide…  ⌘↩").buttonStyle(.borderedProminent).id("E6").callout(6, alignment: .top)
   }
```
