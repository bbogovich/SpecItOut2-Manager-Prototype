---
id: DLG-DEF-01.CR-2
target: DLG-DEF-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: 862826cf72d4
to: ee574790842b
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -7,9 +7,9 @@
   Form {
-    TextField("Title", text: "Export a call sheet as PDF").id("E1").callout(1)
-    TextEditor(text: "People who cannot open the app need the sheet as a file. They should get one page per day, readable on a phone.").frame(height: 110).id("E2").callout(2).ref("F-DEF-1.AC1")
-    Picker("Priority", selection: "Medium") { Text("High"); Text("Medium"); Text("Low") }.id("E3").callout(3)
-    Picker("Personas", selection: "Production coordinator") { Text("Production coordinator"); Text("Crew member") }.id("E4").callout(4)
+    TextField("Title", text: "Export a call sheet as PDF").id("E1").callout(1, alignment: .topTrailing)
+    TextEditor(text: "People who cannot open the app need the sheet as a file. They should get one page per day, readable on a phone.").frame(height: 110).id("E2").callout(2, alignment: .topTrailing).ref("F-DEF-1.AC1")
+    Picker("Priority", selection: "Medium") { Text("High"); Text("Medium"); Text("Low") }.id("E3").callout(3, alignment: .topTrailing)
+    Picker("Personas", selection: "Production coordinator") { Text("Production coordinator"); Text("Crew member") }.id("E4").callout(4, alignment: .topTrailing)
   }
   Text("An agent drafts criteria, use cases and personas from the brief. Nothing is approved until you decide it.").font(.caption).foregroundStyle(.secondary)
-  HStack { Spacer(); Button("Cancel"); Button("File feature").buttonStyle(.borderedProminent).id("E5").callout(5) }
+  HStack { Spacer(); Button("Cancel"); Button("File feature").buttonStyle(.borderedProminent).id("E5").callout(5, alignment: .topTrailing) }
 }
```
