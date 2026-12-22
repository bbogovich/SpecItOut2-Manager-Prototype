---
id: DLG-SHELL-05.CR-3
target: DLG-SHELL-05
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: labels shown once; markers on buttons placed above them; widths that fit"
pins: [definition@0.2.0]
from: 0001e0ce49a3
to: f42ece6a9b7e
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -14,3 +14,3 @@
   HStack { Text("Intake: an unclear passage belongs to CallSheet-Spec").font(.caption); Spacer(); Button("Check where it belongs") }.id("E5").callout(5, alignment: .topTrailing)
-  HStack { Spacer(); Button("Cancel"); Button("File").buttonStyle(.borderedProminent).id("E6").callout(6, alignment: .topTrailing) }
+  HStack { Spacer(); Button("Cancel"); Button("File").buttonStyle(.borderedProminent).id("E6").callout(6, alignment: .top) }
 }
```
