---
id: DLG-SET-03.CR-3
target: DLG-SET-03
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: labels shown once; markers on buttons placed above them; widths that fit"
pins: [definition@0.2.0]
from: 0bd3475dc05a
to: 6272fe307931
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -14,3 +14,3 @@
   Checkbox("I agree to this change", isOn: true).id("E4").callout(4, alignment: .topTrailing)
-  HStack { Spacer(); Button("Cancel"); Button("Apply").buttonStyle(.borderedProminent).id("E5").callout(5, alignment: .topTrailing) }
+  HStack { Spacer(); Button("Cancel"); Button("Apply").buttonStyle(.borderedProminent).id("E5").callout(5, alignment: .top) }
 }
```
