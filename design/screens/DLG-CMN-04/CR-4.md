---
id: DLG-CMN-04.CR-4
target: DLG-CMN-04
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: labels shown once; markers on buttons placed above them; widths that fit"
pins: [definition@0.2.0]
from: 1a619ccaa3c0
to: 9a9f6b11e263
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -13,3 +13,3 @@
   DisclosureGroup("Show log") { TerminalPane(lines: ["error: forge token alias keychain:callsheet not found"]) }.id("E3").callout(3, alignment: .topTrailing)
-  HStack { Button("Fix setup…").id("E4").callout(4, alignment: .topTrailing); Spacer(); Button("Close"); Button("Retry").buttonStyle(.borderedProminent).id("E5").callout(5, alignment: .topTrailing) }
+  HStack { Button("Fix setup…").id("E4").callout(4, alignment: .top); Spacer(); Button("Close"); Button("Retry").buttonStyle(.borderedProminent).id("E5").callout(5, alignment: .top) }
 }
```
