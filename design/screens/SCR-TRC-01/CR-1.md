---
id: SCR-TRC-01.CR-1
target: SCR-TRC-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: 6b9200095d62
to: 4faba15407ed
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -2,3 +2,3 @@
 import "sio/shell"
-@Screen(title: "Forward and backward trace — SpecItOut", id: "SCR-TRC-01", device: .desktop, chrome: "none")
+@Screen(title: "Forward and backward trace — SpecItOut", id: "SCR-TRC-01", device: .desktop, chrome: "macos")
 
@@ -6,8 +6,8 @@
   VStack(alignment: .leading, spacing: 8) {
-    HStack { Text("Trace").font(.title2); TextField("ID, file or symbol", text: "R-CAL-004").frame(width: 220); Toggle("Cost", isOn: false); Spacer(); Picker("Direction", selection: "Both") { Text("Back"); Text("Both"); Text("Forward") }.pickerStyle(.segmented) }.id("E1")
+    HStack { Text("Trace").font(.title2); TextField("ID, file or symbol", text: "R-CAL-004").frame(width: 220); Toggle("Cost", isOn: false); Spacer(); Picker("Direction", selection: "Both") { Text("Back"); Text("Both"); Text("Forward") }.pickerStyle(.segmented) }.id("E1").callout(1)
     HStack(alignment: .top, spacing: 14) {
-      VStack(alignment: .leading, spacing: 4) { Text("Feature").font(.caption).foregroundStyle(.secondary); IDChip(id: "F-12"); Text("Call times").font(.caption); Text("Design").font(.caption).foregroundStyle(.secondary); IDChip(id: "UC-DEF-05"); IDChip(id: "SCR-DEF-03") }.id("E2")
-      VStack(alignment: .leading, spacing: 4) { Text("Requirement").font(.caption).foregroundStyle(.secondary); IDChip(id: "R-CAL-004").background("#e7f5ff"); Text("v1.2.0").font(.caption) }.id("E3")
-      VStack(alignment: .leading, spacing: 4) { Text("Issue").font(.caption).foregroundStyle(.secondary); IDChip(id: "#41"); Pill(text: "verified", tint: "#2f9e44"); IDChip(id: "#57"); Pill(text: "in-review", tint: "#1c7ed6") }.id("E4")
-      VStack(alignment: .leading, spacing: 4) { Text("Commit · test · docs").font(.caption).foregroundStyle(.secondary); Text("a1b2c3d Spec-Ref R-CAL-004").font(.caption).monospaced(); IDChip(id: "TC-12"); Text("TC-13 — not found").font(.caption).foregroundStyle("#e03131") }.id("E5")
+      VStack(alignment: .leading, spacing: 4) { Text("Feature").font(.caption).foregroundStyle(.secondary); IDChip(id: "F-12"); Text("Call times").font(.caption); Text("Design").font(.caption).foregroundStyle(.secondary); IDChip(id: "UC-DEF-05"); IDChip(id: "SCR-DEF-03") }.id("E2").callout(2)
+      VStack(alignment: .leading, spacing: 4) { Text("Requirement").font(.caption).foregroundStyle(.secondary); IDChip(id: "R-CAL-004").background("#e7f5ff"); Text("v1.2.0").font(.caption) }.id("E3").callout(3)
+      VStack(alignment: .leading, spacing: 4) { Text("Issue").font(.caption).foregroundStyle(.secondary); IDChip(id: "#41"); Pill(text: "verified", tint: "#2f9e44"); IDChip(id: "#57"); Pill(text: "in-review", tint: "#1c7ed6") }.id("E4").callout(4)
+      VStack(alignment: .leading, spacing: 4) { Text("Commit · test · docs").font(.caption).foregroundStyle(.secondary); Text("a1b2c3d Spec-Ref R-CAL-004").font(.caption).monospaced(); IDChip(id: "TC-12"); Text("TC-13 — not found").font(.caption).foregroundStyle("#e03131") }.id("E5").callout(5)
       VStack(alignment: .leading, spacing: 4) { Text("Release").font(.caption).foregroundStyle(.secondary); Pill(text: "1.3.0 planned", tint: "#868e96") }
@@ -19,3 +19,3 @@
   VStack(alignment: .leading, spacing: 6) { Text("R-CAL-004").font(.headline); Text("Notify members within one minute of a call-time change.").font(.callout); Text("Cited at 1.1.0, now 1.2.0").font(.caption).foregroundStyle("#f08c00"); Button("Open in SpecItOut").buttonStyle(.borderedProminent) }
-  .padding(10).frame(width: 300).id("E6")
+  .padding(10).frame(width: 300).id("E6").callout(6)
 } terminal: {
```
