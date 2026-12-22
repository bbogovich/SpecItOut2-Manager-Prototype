---
id: SCR-CST-01.CR-2
target: SCR-CST-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: 5f96aec55178
to: d511f0a375b6
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -6,3 +6,3 @@
   VStack(alignment: .leading, spacing: 8) {
-    HStack { Text("Cost").font(.title2); Spacer(); Picker("By", selection: "requirement") { Text("requirement"); Text("issue"); Text("task"); Text("model"); Text("agent") }.pickerStyle(.segmented); Picker("Period", selection: "November") { Text("November"); Text("October") }; Button("Export CSV", systemImage: "square.and.arrow.up") }.id("E1").callout(1)
+    HStack { Text("Cost").font(.title2); Spacer(); Picker("By", selection: "requirement") { Text("requirement"); Text("issue"); Text("task"); Text("model"); Text("agent") }.pickerStyle(.segmented); Picker("Period", selection: "November") { Text("November"); Text("October") }; Button("Export CSV", systemImage: "square.and.arrow.up") }.id("E1").callout(1, alignment: .topTrailing)
     Table {
@@ -13,4 +13,4 @@
     }
-    .id("E2").callout(2)
-    Text("Total 1.6M tokens · $18.80 · priced from ~/.claude/specitout.json").font(.caption).foregroundStyle(.secondary).id("E3").callout(3)
+    .id("E2").callout(2, alignment: .topTrailing)
+    Text("Total 1.6M tokens · $18.80 · priced from ~/.claude/specitout.json").font(.caption).foregroundStyle(.secondary).id("E3").callout(3, alignment: .topTrailing)
   }
```
