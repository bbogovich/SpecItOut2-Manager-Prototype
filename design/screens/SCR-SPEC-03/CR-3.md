---
id: SCR-SPEC-03.CR-3
target: SCR-SPEC-03
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: labels shown once; markers on buttons placed above them; widths that fit"
pins: [definition@0.2.0]
from: c3ddf0fcecf1
to: 17df694d840c
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -11,3 +11,3 @@
       Spacer()
-      Button("Approve change set…").buttonStyle(.borderedProminent).id("E1").callout(1, alignment: .topTrailing).ref("F-SPEC-4.AC1")
+      Button("Approve change set…").buttonStyle(.borderedProminent).id("E1").callout(1, alignment: .top).ref("F-SPEC-4.AC1")
     }
```
