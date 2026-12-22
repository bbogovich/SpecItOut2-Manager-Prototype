---
id: SCR-SESS-01.CR-3
target: SCR-SESS-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: e70ff1e11d17
to: ef2c0e7557b5
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -15,3 +15,3 @@
   .padding(6)
-  .id("E1").callout(1)
+  .id("E1").callout(1, alignment: .topTrailing)
   Divider()
@@ -28,3 +28,3 @@
   .padding(8)
-  .id("E2").callout(2)
+  .id("E2").callout(2, alignment: .topTrailing)
   HStack(spacing: 8) {
@@ -35,5 +35,5 @@
   .padding(8).background("#fff4e0")
-  .id("E4").callout(4)
+  .id("E4").callout(4, alignment: .topTrailing)
   TerminalPane(lines: ["⏺ vio run play --issue 12", "  Do you want to run this command?", "  │ vio commit 12 --summary \"Add shot grid\"", "  ❯ 1. Yes   2. Yes, and don't ask again   3. No", "", "  (answer here — the app never types into this prompt)"])
-    .id("E3").callout(3)
+    .id("E3").callout(3, alignment: .topTrailing)
 }
```
