---
id: DLG-SHELL-03.CR-2
target: DLG-SHELL-03
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: 6f3861468c04
to: 96dc6aa1f315
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -9,3 +9,3 @@
     Row("Side projects", subtitle: "~/Projects/Side", detail: "2")
-  }.id("E1").callout(1)
+  }.id("E1").callout(1, alignment: .topTrailing)
   Text("PROJECTS IN CALLSHEET").font(.caption).foregroundStyle(.secondary)
@@ -16,5 +16,5 @@
     Row("ShotList-Prototype", subtitle: "prototype", detail: "Open in VibeItOut")
-  }.id("E2").callout(2)
+  }.id("E2").callout(2, alignment: .topTrailing)
   Divider()
-  VStack(alignment: .leading, spacing: 4) { Text("Open in New Window"); Text("Add Projects…"); Text("Manage Workspaces…") }.id("E3").callout(3)
+  VStack(alignment: .leading, spacing: 4) { Text("Open in New Window"); Text("Add Projects…"); Text("Manage Workspaces…") }.id("E3").callout(3, alignment: .topTrailing)
 }
```
