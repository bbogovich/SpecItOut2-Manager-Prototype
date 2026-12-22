---
id: SCR-ARC-04.CR-3
target: SCR-ARC-04
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: labels shown once; markers on buttons placed above them; widths that fit"
pins: [definition@0.2.0]
from: 3825c2ecea94
to: 9be685a664b3
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -25,3 +25,3 @@
     .id("E3").callout(3, alignment: .topTrailing)
-    HStack { Button("Open in Architecture"); Spacer(); Button("Send feedback…"); Button("Approve requirements…").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .topTrailing) }
+    HStack { Button("Open in Architecture"); Spacer(); Button("Send feedback…"); Button("Approve requirements…").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .top) }
     Spacer()
```
