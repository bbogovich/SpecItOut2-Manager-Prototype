---
id: SCR-SET-03.CR-3
target: SCR-SET-03
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: labels shown once; markers on buttons placed above them; widths that fit"
pins: [definition@0.2.0]
from: 2479d7eb6402
to: 4a0c32a819ef
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -17,4 +17,4 @@
   Form {
-    LabeledContent("CallSheet-macOS") { HStack { Picker("Host", selection: "Claude Code") { Text("Claude Code") }; Text("starts in ~/Projects/CallSheet/CallSheet-macOS").font(.caption).foregroundStyle(.secondary); Pill(text: "trusted", tint: "#2f9e44") } }
-    LabeledContent("ShotList-Prototype") { HStack { Picker("Host", selection: "Claude Code") { Text("Claude Code") }; Text("starts in ~/Projects/ShotList-Prototype").font(.caption).foregroundStyle(.secondary); Pill(text: "waiting for you", tint: "#f08c00") } }
+    LabeledContent("CallSheet-macOS") { HStack { Picker("Host", selection: "Claude Code") { Text("Claude Code") }.labelsHidden(); Text("starts in ~/Projects/CallSheet/CallSheet-macOS").font(.caption).foregroundStyle(.secondary); Pill(text: "trusted", tint: "#2f9e44") } }
+    LabeledContent("ShotList-Prototype") { HStack { Picker("Host", selection: "Claude Code") { Text("Claude Code") }.labelsHidden(); Text("starts in ~/Projects/ShotList-Prototype").font(.caption).foregroundStyle(.secondary); Pill(text: "waiting for you", tint: "#f08c00") } }
   }
@@ -28,5 +28,5 @@
   .id("E4").callout(4, alignment: .topTrailing).ref("F-SET-5.AC3")
-  HStack { Text("Sessions never start in your home folder.").font(.caption).foregroundStyle(.secondary); Spacer(); Button("Revert"); Button("Apply").buttonStyle(.borderedProminent).id("E5").callout(5, alignment: .topTrailing) }
+  HStack { Text("Sessions never start in your home folder.").font(.caption).foregroundStyle(.secondary); Spacer(); Button("Revert"); Button("Apply").buttonStyle(.borderedProminent).id("E5").callout(5, alignment: .top) }
 }
 .padding(16)
-.frame(width: 780)
+.frame(width: 960)
```
