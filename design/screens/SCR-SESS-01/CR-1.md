---
id: SCR-SESS-01.CR-1
target: SCR-SESS-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: d298deaa064c
to: d91736e77db7
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -15,3 +15,3 @@
   .padding(6)
-  .id("E1")
+  .id("E1").callout(1)
   Divider()
@@ -28,3 +28,3 @@
   .padding(8)
-  .id("E2")
+  .id("E2").callout(2)
   HStack(spacing: 8) {
@@ -35,5 +35,5 @@
   .padding(8).background("#fff4e0")
-  .id("E4")
+  .id("E4").callout(4)
   Terminal(lines: ["⏺ vio run play --issue 12", "  Do you want to run this command?", "  │ vio commit 12 --summary \"Add shot grid\"", "  ❯ 1. Yes   2. Yes, and don't ask again   3. No", "", "  (answer here — the app never types into this prompt)"])
-    .id("E3")
+    .id("E3").callout(3)
 }
```
