---
id: DLG-DEF-03.CR-3
target: DLG-DEF-03
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: labels shown once; markers on buttons placed above them; widths that fit"
pins: [definition@0.2.0]
from: 3e0c44b4ee0e
to: 8508fd42e6e5
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -14,3 +14,3 @@
   }.padding(8).border(.separator).cornerRadius(6).id("E3").callout(3, alignment: .topTrailing).ref("F-DEF-4.AC3")
-  HStack { Spacer(); Button("Cancel"); Button("Withdraw…").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .topTrailing) }
+  HStack { Spacer(); Button("Cancel"); Button("Withdraw…").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .top) }
 }
```
