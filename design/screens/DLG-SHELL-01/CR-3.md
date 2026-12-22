---
id: DLG-SHELL-01.CR-3
target: DLG-SHELL-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: labels shown once; markers on buttons placed above them; widths that fit"
pins: [definition@0.2.0]
from: 5e355bcfbf44
to: bb61bcf19cd4
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -5,3 +5,3 @@
 VStack(alignment: .leading, spacing: 8) {
-  HStack { SearchField("Open or search…").id("E1").callout(1, alignment: .topTrailing); Button("All projects", systemImage: "chevron.up.down").id("E2").callout(2, alignment: .topTrailing) }
+  HStack { SearchField("Open or search…").id("E1").callout(1, alignment: .topTrailing); Button("All projects", systemImage: "chevron.up.down").id("E2").callout(2, alignment: .top) }
   HStack(alignment: .top, spacing: 0) {
```
