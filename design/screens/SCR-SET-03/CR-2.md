---
id: SCR-SET-03.CR-2
target: SCR-SET-03
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: da9ac020a7cb
to: 2479d7eb6402
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -7,3 +7,3 @@
     Text("General"); Text("Accounts and forges"); Text("Agents and models"); Text("Notifications"); Text("Terminal"); Text("Pricing")
-  }.pickerStyle(.segmented).id("E1").callout(1)
+  }.pickerStyle(.segmented).id("E1").callout(1, alignment: .topTrailing)
   Text("Agent hosts").font(.headline)
@@ -14,3 +14,3 @@
   }
-  .id("E2").callout(2)
+  .id("E2").callout(2, alignment: .topTrailing)
   Text("Project host and start folder").font(.headline)
@@ -20,3 +20,3 @@
   }
-  .id("E3").callout(3).ref("F-SET-5.AC2")
+  .id("E3").callout(3, alignment: .topTrailing).ref("F-SET-5.AC2")
   Text("Models and delegation").font(.headline)
@@ -27,4 +27,4 @@
   }
-  .id("E4").callout(4).ref("F-SET-5.AC3")
-  HStack { Text("Sessions never start in your home folder.").font(.caption).foregroundStyle(.secondary); Spacer(); Button("Revert"); Button("Apply").buttonStyle(.borderedProminent).id("E5").callout(5) }
+  .id("E4").callout(4, alignment: .topTrailing).ref("F-SET-5.AC3")
+  HStack { Text("Sessions never start in your home folder.").font(.caption).foregroundStyle(.secondary); Spacer(); Button("Revert"); Button("Apply").buttonStyle(.borderedProminent).id("E5").callout(5, alignment: .topTrailing) }
 }
```
