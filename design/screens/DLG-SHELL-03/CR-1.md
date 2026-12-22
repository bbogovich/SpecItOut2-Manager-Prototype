---
id: DLG-SHELL-03.CR-1
target: DLG-SHELL-03
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: 65dbfec1e1bf
to: 6f3861468c04
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -9,3 +9,3 @@
     Row("Side projects", subtitle: "~/Projects/Side", detail: "2")
-  }.id("E1")
+  }.id("E1").callout(1)
   Text("PROJECTS IN CALLSHEET").font(.caption).foregroundStyle(.secondary)
@@ -16,5 +16,5 @@
     Row("ShotList-Prototype", subtitle: "prototype", detail: "Open in VibeItOut")
-  }.id("E2")
+  }.id("E2").callout(2)
   Divider()
-  VStack(alignment: .leading, spacing: 4) { Text("Open in New Window"); Text("Add Projects…"); Text("Manage Workspaces…") }.id("E3")
+  VStack(alignment: .leading, spacing: 4) { Text("Open in New Window"); Text("Add Projects…"); Text("Manage Workspaces…") }.id("E3").callout(3)
 }
```
