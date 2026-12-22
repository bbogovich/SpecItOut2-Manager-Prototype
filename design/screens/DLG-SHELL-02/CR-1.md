---
id: DLG-SHELL-02.CR-1
target: DLG-SHELL-02
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: 4a0d2b400b97
to: 4010e00da980
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -10,6 +10,6 @@
     Row("Spec Maintainer", subtitle: "Specify", detail: "0")
-  }.id("E1")
+  }.id("E1").callout(1)
   Divider()
-  Row("All my roles", subtitle: "4 decisions, each marked with its role").id("E2")
-  Text("Changing the role changes the Inbox, the default view and the decision controls. Your decisions are recorded in this role.").font(.caption).foregroundStyle(.secondary).id("E3")
+  Row("All my roles", subtitle: "4 decisions, each marked with its role").id("E2").callout(2)
+  Text("Changing the role changes the Inbox, the default view and the decision controls. Your decisions are recorded in this role.").font(.caption).foregroundStyle(.secondary).id("E3").callout(3)
 }
```
