---
id: SCR-SET-01.CR-1
target: SCR-SET-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: d77a21581aa7
to: e0f8a75b6c40
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -2,3 +2,3 @@
 import "sio/shell"
-@Screen(title: "Welcome and setup checklist", id: "SCR-SET-01", device: .fit, chrome: "none")
+@Screen(title: "Welcome and setup checklist", id: "SCR-SET-01", device: .fit, chrome: "macos")
 
@@ -43,4 +43,3 @@
   }
-  .frame(height: 300)
-  .id("E1")
+  .id("E1").callout(1)
   .ref("F-SET-1.AC1")
@@ -52,9 +51,9 @@
   .padding(8).border(.separator).cornerRadius(6)
-  .id("E2")
+  .id("E2").callout(2)
   .ref("F-SET-1.AC2")
   HStack {
-    Button("Check again", systemImage: "arrow.clockwise").id("E3")
+    Button("Check again", systemImage: "arrow.clockwise").id("E3").callout(3)
     Text("5 of 8 ok · vault functions are unavailable until the vault is set").font(.caption).foregroundStyle(.secondary)
     Spacer()
-    Button("Continue").buttonStyle(.borderedProminent).id("E4")
+    Button("Continue").buttonStyle(.borderedProminent).id("E4").callout(4)
   }
```
