---
id: SCR-CST-01.CR-1
target: SCR-CST-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: adaaf30bdb83
to: 5f96aec55178
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -2,3 +2,3 @@
 import "sio/shell"
-@Screen(title: "Cost report — SpecItOut", id: "SCR-CST-01", device: .desktop, chrome: "none")
+@Screen(title: "Cost report — SpecItOut", id: "SCR-CST-01", device: .desktop, chrome: "macos")
 
@@ -6,3 +6,3 @@
   VStack(alignment: .leading, spacing: 8) {
-    HStack { Text("Cost").font(.title2); Spacer(); Picker("By", selection: "requirement") { Text("requirement"); Text("issue"); Text("task"); Text("model"); Text("agent") }.pickerStyle(.segmented); Picker("Period", selection: "November") { Text("November"); Text("October") }; Button("Export CSV", systemImage: "square.and.arrow.up") }.id("E1")
+    HStack { Text("Cost").font(.title2); Spacer(); Picker("By", selection: "requirement") { Text("requirement"); Text("issue"); Text("task"); Text("model"); Text("agent") }.pickerStyle(.segmented); Picker("Period", selection: "November") { Text("November"); Text("October") }; Button("Export CSV", systemImage: "square.and.arrow.up") }.id("E1").callout(1)
     Table {
@@ -13,4 +13,4 @@
     }
-    .id("E2")
-    Text("Total 1.6M tokens · $18.80 · priced from ~/.claude/specitout.json").font(.caption).foregroundStyle(.secondary).id("E3")
+    .id("E2").callout(2)
+    Text("Total 1.6M tokens · $18.80 · priced from ~/.claude/specitout.json").font(.caption).foregroundStyle(.secondary).id("E3").callout(3)
   }
```
