---
id: SCR-SESS-01.CR-2
target: SCR-SESS-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: session output drawn as the embedded terminal pane"
pins: [definition@0.2.0]
from: d91736e77db7
to: e70ff1e11d17
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -36,3 +36,3 @@
   .id("E4").callout(4)
-  Terminal(lines: ["⏺ vio run play --issue 12", "  Do you want to run this command?", "  │ vio commit 12 --summary \"Add shot grid\"", "  ❯ 1. Yes   2. Yes, and don't ask again   3. No", "", "  (answer here — the app never types into this prompt)"])
+  TerminalPane(lines: ["⏺ vio run play --issue 12", "  Do you want to run this command?", "  │ vio commit 12 --summary \"Add shot grid\"", "  ❯ 1. Yes   2. Yes, and don't ask again   3. No", "", "  (answer here — the app never types into this prompt)"])
     .id("E3").callout(3)
```
