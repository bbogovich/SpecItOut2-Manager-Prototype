---
id: DLG-SHELL-04.CR-3
target: DLG-SHELL-04
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: labels shown once; markers on buttons placed above them; widths that fit"
pins: [definition@0.2.0]
from: c796223e1bfb
to: 898cd2225d60
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -13,3 +13,3 @@
   Text("Still running after you leave: Implementer · #43").font(.caption).id("E5").callout(5, alignment: .topTrailing)
-  HStack { Button("Draft with agent", systemImage: "sparkles").id("E6").callout(6, alignment: .topTrailing); Spacer(); Button("Cancel"); Button("Save").buttonStyle(.borderedProminent).id("E7").callout(7, alignment: .topTrailing) }
+  HStack { Button("Draft with agent", systemImage: "sparkles").id("E6").callout(6, alignment: .top); Spacer(); Button("Cancel"); Button("Save").buttonStyle(.borderedProminent).id("E7").callout(7, alignment: .top) }
 }
```
