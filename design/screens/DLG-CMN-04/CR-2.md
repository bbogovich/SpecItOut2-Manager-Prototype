---
id: DLG-CMN-04.CR-2
target: DLG-CMN-04
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: session output drawn as the embedded terminal pane"
pins: [definition@0.2.0]
from: 85261e330783
to: 57c1c5b8f1f8
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -12,3 +12,3 @@
   }
-  DisclosureGroup("Show log") { Terminal(lines: ["error: forge token alias keychain:callsheet not found"]) }.id("E3").callout(3)
+  DisclosureGroup("Show log") { TerminalPane(lines: ["error: forge token alias keychain:callsheet not found"]) }.id("E3").callout(3)
   HStack { Button("Fix setup…").id("E4").callout(4); Spacer(); Button("Close"); Button("Retry").buttonStyle(.borderedProminent).id("E5").callout(5) }
```
