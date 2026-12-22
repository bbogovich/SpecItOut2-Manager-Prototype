---
id: SCR-SET-01.CR-3
target: SCR-SET-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: labels shown once; markers on buttons placed above them; widths that fit"
pins: [definition@0.2.0]
from: 049cfc97d33e
to: 9172d5effa83
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -54,6 +54,6 @@
   HStack {
-    Button("Check again", systemImage: "arrow.clockwise").id("E3").callout(3, alignment: .topTrailing)
+    Button("Check again", systemImage: "arrow.clockwise").id("E3").callout(3, alignment: .top)
     Text("5 of 8 ok · vault functions are unavailable until the vault is set").font(.caption).foregroundStyle(.secondary)
     Spacer()
-    Button("Continue").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .topTrailing)
+    Button("Continue").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .top)
   }
```
