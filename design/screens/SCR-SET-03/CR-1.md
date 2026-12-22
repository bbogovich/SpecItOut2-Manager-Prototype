---
id: SCR-SET-03.CR-1
target: SCR-SET-03
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: 6487f92257bc
to: da9ac020a7cb
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -2,3 +2,3 @@
 import "sio/shell"
-@Screen(title: "Settings — Agents and models", id: "SCR-SET-03", device: .fit, chrome: "none")
+@Screen(title: "Settings — Agents and models", id: "SCR-SET-03", device: .fit, chrome: "macos")
 
@@ -7,3 +7,3 @@
     Text("General"); Text("Accounts and forges"); Text("Agents and models"); Text("Notifications"); Text("Terminal"); Text("Pricing")
-  }.pickerStyle(.segmented).id("E1")
+  }.pickerStyle(.segmented).id("E1").callout(1)
   Text("Agent hosts").font(.headline)
@@ -14,3 +14,3 @@
   }
-  .frame(height: 90).id("E2")
+  .id("E2").callout(2)
   Text("Project host and start folder").font(.headline)
@@ -20,3 +20,3 @@
   }
-  .id("E3").ref("F-SET-5.AC2")
+  .id("E3").callout(3).ref("F-SET-5.AC2")
   Text("Models and delegation").font(.headline)
@@ -27,4 +27,4 @@
   }
-  .frame(height: 120).id("E4").ref("F-SET-5.AC3")
-  HStack { Text("Sessions never start in your home folder.").font(.caption).foregroundStyle(.secondary); Spacer(); Button("Revert"); Button("Apply").buttonStyle(.borderedProminent).id("E5") }
+  .id("E4").callout(4).ref("F-SET-5.AC3")
+  HStack { Text("Sessions never start in your home folder.").font(.caption).foregroundStyle(.secondary); Spacer(); Button("Revert"); Button("Apply").buttonStyle(.borderedProminent).id("E5").callout(5) }
 }
```
