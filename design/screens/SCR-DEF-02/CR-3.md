---
id: SCR-DEF-02.CR-3
target: SCR-DEF-02
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: labels shown once; markers on buttons placed above them; widths that fit"
pins: [definition@0.2.0]
from: ded7b28a96af
to: 6d34de609dbd
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -15,3 +15,3 @@
       Button("Change request…")
-      Button("Approve…").buttonStyle(.borderedProminent).disabled(true).id("E1").callout(1, alignment: .topTrailing).ref("F-DEF-2.AC1")
+      Button("Approve…").buttonStyle(.borderedProminent).disabled(true).id("E1").callout(1, alignment: .top).ref("F-DEF-2.AC1")
     }
```
