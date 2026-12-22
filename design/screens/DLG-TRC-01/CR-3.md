---
id: DLG-TRC-01.CR-3
target: DLG-TRC-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: labels shown once; markers on buttons placed above them; widths that fit"
pins: [definition@0.2.0]
from: b61654bbafcc
to: 341b5bd619e8
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -9,3 +9,3 @@
   Text("This repins UC-DEF-05 to definition 0.4.0 and posts the reason on issue #44, as Product Owner (ana).").font(.caption).foregroundStyle(.secondary).id("E3").callout(3, alignment: .topTrailing)
-  HStack { Spacer(); Button("Cancel"); Button("Confirm").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .topTrailing) }
+  HStack { Spacer(); Button("Cancel"); Button("Confirm").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .top) }
 }
```
