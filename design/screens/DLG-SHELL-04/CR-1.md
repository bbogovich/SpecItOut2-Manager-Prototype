---
id: DLG-SHELL-04.CR-1
target: DLG-SHELL-04
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: b9b7e8f465d8
to: 45d99b2f42fe
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -6,10 +6,10 @@
   Text("End sitting · CallSheet").font(.title3)
-  Text("Last note, ben, Tuesday: F-12 waits on the rounding decision; #41 passing; ask ana about time zones.").font(.caption).foregroundStyle(.secondary).id("E1")
+  Text("Last note, ben, Tuesday: F-12 waits on the rounding decision; #41 passing; ask ana about time zones.").font(.caption).foregroundStyle(.secondary).id("E1").callout(1)
   Form {
-    TextEditor(text: "F-12 approved. #41 implemented, review report generated.").frame(height: 50).id("E2")
-    TextEditor(text: "Approve #41 review. Answer #57 (time zone). Start F-14 design.").frame(height: 50).id("E3")
-    TextEditor(text: "Does F-14 need paper output? Ask the production office.").frame(height: 50).id("E4")
+    TextEditor(text: "F-12 approved. #41 implemented, review report generated.").frame(height: 50).id("E2").callout(2)
+    TextEditor(text: "Approve #41 review. Answer #57 (time zone). Start F-14 design.").frame(height: 50).id("E3").callout(3)
+    TextEditor(text: "Does F-14 need paper output? Ask the production office.").frame(height: 50).id("E4").callout(4)
   }
-  Text("Still running after you leave: Implementer · #43").font(.caption).id("E5")
-  HStack { Button("Draft with agent", systemImage: "sparkles").id("E6"); Spacer(); Button("Cancel"); Button("Save").buttonStyle(.borderedProminent).id("E7") }
+  Text("Still running after you leave: Implementer · #43").font(.caption).id("E5").callout(5)
+  HStack { Button("Draft with agent", systemImage: "sparkles").id("E6").callout(6); Spacer(); Button("Cancel"); Button("Save").buttonStyle(.borderedProminent).id("E7").callout(7) }
 }
```
