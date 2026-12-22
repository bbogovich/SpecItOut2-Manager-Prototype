---
id: DLG-INIT-03.CR-2
target: DLG-INIT-03
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: 1a96946a2dfe
to: 6c56956dffb8
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -6,14 +6,14 @@
   Form {
-    TextField("Name", text: "ShotList-Prototype").id("E1")
-    LabeledContent("Folder") { HStack { Text("~/Projects/ShotList-Prototype").font(.callout); Spacer(); Button("Choose…") } }.id("E2")
+    TextField("Name", text: "ShotList-Prototype").id("E1").callout(1)
+    LabeledContent("Folder") { HStack { Text("~/Projects/ShotList-Prototype").font(.callout); Spacer(); Button("Choose…") } }.id("E2").callout(2)
     Picker("Kind", selection: "app") { Text("app"); Text("library"); Text("cli"); Text("service") }
-    HStack { Picker("Language", selection: "swift") { Text("swift") }; Picker("Platform", selection: "macos") { Text("macos") }; Picker("Template", selection: "swift-app") { Text("swift-app") } }.id("E3")
+    HStack { Picker("Language", selection: "swift") { Text("swift") }; Picker("Platform", selection: "macos") { Text("macos") }; Picker("Template", selection: "swift-app") { Text("swift-app") } }.id("E3").callout(3)
   }
   Text("Describe the idea").font(.headline)
-  TextEditor(text: "A shot list for a film shoot: scenes, shots, takes and status. A script supervisor ticks off takes on an iPad on set and sees which shots remain.").frame(height: 90).id("E4").ref("F-INIT-3.AC1")
+  TextEditor(text: "A shot list for a film shoot: scenes, shots, takes and status. A script supervisor ticks off takes on an iPad on set and sees which shots remain.").frame(height: 90).id("E4").callout(4).ref("F-INIT-3.AC1")
   Text("Stored word for word as the prototype's first source, SRC-1.").font(.caption).foregroundStyle(.secondary)
   Text("Forge").font(.headline)
-  RadioGroup("Forge", selection: "github") { RadioButton("Create a GitHub repository (ana-films/ShotList-Prototype, private)"); RadioButton("Stay local") }.id("E5")
-  Text("Plan: repository, ShotList-Prototype.docs worktree on branch docs, branch issues, CLAUDE.md, .claude/settings.json enabling vibeitout").font(.caption).foregroundStyle(.secondary).id("E6").ref("F-INIT-3.AC2")
-  HStack { Spacer(); Button("Cancel"); Button("Create and open in VibeItOut").buttonStyle(.borderedProminent).id("E7") }
+  RadioGroup("Forge", selection: "github") { RadioButton("Create a GitHub repository (ana-films/ShotList-Prototype, private)"); RadioButton("Stay local") }.id("E5").callout(5)
+  Text("Plan: repository, ShotList-Prototype.docs worktree on branch docs, branch issues, CLAUDE.md, .claude/settings.json enabling vibeitout").font(.caption).foregroundStyle(.secondary).id("E6").callout(6).ref("F-INIT-3.AC2")
+  HStack { Spacer(); Button("Cancel"); Button("Create and open in VibeItOut").buttonStyle(.borderedProminent).id("E7").callout(7) }
 }
```
