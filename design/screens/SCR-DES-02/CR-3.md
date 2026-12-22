---
id: SCR-DES-02.CR-3
target: SCR-DES-02
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: labels shown once; markers on buttons placed above them; widths that fit"
pins: [definition@0.2.0]
from: c6eb7f1d80f4
to: 876025912a84
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -24,3 +24,3 @@
     Pill(text: "Base moved: current is now 0.3.2. Showing three-way.", tint: "#f08c00").id("E3").callout(3, alignment: .topTrailing)
-    HStack { Button("Comment"); Spacer(); Button("Submit change").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .topTrailing) }
+    HStack { Button("Comment"); Spacer(); Button("Submit change").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .top) }
     Spacer()
```
