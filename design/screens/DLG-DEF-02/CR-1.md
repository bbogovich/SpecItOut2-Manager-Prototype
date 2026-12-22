---
id: DLG-DEF-02.CR-1
target: DLG-DEF-02
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: 586c6e18af3c
to: 049915edb1b5
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -7,3 +7,3 @@
   Text("Call times per department · defined at 0.4.0").font(.caption).foregroundStyle(.secondary)
-  SegmentedControl(items: ["Additive", "Revision"], selected: "Revision").id("E1")
+  SegmentedControl(items: ["Additive", "Revision"], selected: "Revision").id("E1").callout(1)
   Text("Supersedes").font(.headline)
@@ -13,6 +13,6 @@
     Checkbox("F-12.AC3  A call time can be copied to the next day.", isOn: false)
-  }.id("E2").ref("F-DEF-1.AC2")
+  }.id("E2").callout(2).ref("F-DEF-1.AC2")
   Form {
-    TextField("Summary", text: "Call times are set per department").id("E3")
-    TextEditor(text: "Crews start at different times; one time per sheet means the sheet is wrong for most people.").frame(height: 60).id("E4")
+    TextField("Summary", text: "Call times are set per department").id("E3").callout(3)
+    TextEditor(text: "Crews start at different times; one time per sheet means the sheet is wrong for most people.").frame(height: 60).id("E4").callout(4)
     Picker("Priority", selection: "High") { Text("High"); Text("Medium") }
@@ -20,3 +20,3 @@
   Text("A revision must name what it supersedes.").font(.caption).foregroundStyle(.secondary)
-  HStack { Spacer(); Button("Cancel"); Button("File change request").buttonStyle(.borderedProminent).id("E5") }
+  HStack { Spacer(); Button("Cancel"); Button("File change request").buttonStyle(.borderedProminent).id("E5").callout(5) }
 }
```
