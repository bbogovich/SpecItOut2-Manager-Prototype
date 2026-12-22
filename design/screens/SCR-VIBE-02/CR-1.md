---
id: SCR-VIBE-02.CR-1
target: SCR-VIBE-02
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: 87ef432b1c21
to: a07800b620ff
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -2,3 +2,3 @@
 import "sio/shell"
-@Screen(title: "Prompt view", id: "SCR-VIBE-02", device: .desktop, chrome: "none")
+@Screen(title: "Prompt view", id: "SCR-VIBE-02", device: .desktop, chrome: "macos")
 
@@ -12,3 +12,3 @@
     }
-    .padding(8).border(.separator).cornerRadius(6).id("E1")
+    .padding(8).border(.separator).cornerRadius(6).id("E1").callout(1)
     VStack(alignment: .leading, spacing: 6) {
@@ -19,4 +19,4 @@
     }
-    .padding(8).id("E2")
-    Text("No code was changed. Code changes only when an issue runs.").font(.caption).foregroundStyle(.secondary).id("E3")
+    .padding(8).id("E2").callout(2)
+    Text("No code was changed. Code changes only when an issue runs.").font(.caption).foregroundStyle(.secondary).id("E3").callout(3)
     Spacer()
@@ -32,3 +32,3 @@
   }
-  .padding(10).frame(width: 260).id("E4")
+  .padding(10).frame(width: 260).id("E4").callout(4)
 } terminal: {
```
