---
id: SCR-SET-01.CR-2
target: SCR-SET-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: e0f8a75b6c40
to: 049cfc97d33e
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -43,3 +43,3 @@
   }
-  .id("E1").callout(1)
+  .id("E1").callout(1, alignment: .topTrailing)
   .ref("F-SET-1.AC1")
@@ -51,9 +51,9 @@
   .padding(8).border(.separator).cornerRadius(6)
-  .id("E2").callout(2)
+  .id("E2").callout(2, alignment: .topTrailing)
   .ref("F-SET-1.AC2")
   HStack {
-    Button("Check again", systemImage: "arrow.clockwise").id("E3").callout(3)
+    Button("Check again", systemImage: "arrow.clockwise").id("E3").callout(3, alignment: .topTrailing)
     Text("5 of 8 ok · vault functions are unavailable until the vault is set").font(.caption).foregroundStyle(.secondary)
     Spacer()
-    Button("Continue").buttonStyle(.borderedProminent).id("E4").callout(4)
+    Button("Continue").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .topTrailing)
   }
```
