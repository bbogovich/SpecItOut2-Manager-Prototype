---
id: SCR-IMPL-02.CR-1
target: SCR-IMPL-02
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: 625e4917fba0
to: db46292e86c9
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -2,3 +2,3 @@
 import "sio/shell"
-@Screen(title: "Issue detail — BuildItOut", id: "SCR-IMPL-02", device: .desktop, chrome: "none")
+@Screen(title: "Issue detail — BuildItOut", id: "SCR-IMPL-02", device: .desktop, chrome: "macos")
 
@@ -21,3 +21,3 @@
         Button("Review work item F-12").buttonStyle(.borderedProminent)
-      }.id("E1")
+      }.id("E1").callout(1)
       VStack(alignment: .leading, spacing: 4) {
@@ -25,3 +25,3 @@
         HStack { IDChip(id: "F-12"); IDChip(id: "R-CAL-004"); IDChip(id: "R-CAL-006"); IDChip(id: "TC-CAL-004.2"); IDChip(id: "UC-DES-12") }
-      }.id("E2")
+      }.id("E2").callout(2)
       VStack(alignment: .leading, spacing: 4) {
@@ -30,3 +30,3 @@
         Text("R-CAL-006 Call-time grid layout · spec 1.2.0").font(.caption)
-      }.id("E3")
+      }.id("E3").callout(3)
       VStack(alignment: .leading, spacing: 4) {
@@ -37,3 +37,3 @@
         Label("Ledger row for R-CAL-006: missing", systemImage: "exclamationmark.triangle")
-      }.font(.caption).id("E5")
+      }.font(.caption).id("E5").callout(5)
       VStack(alignment: .leading, spacing: 4) {
@@ -42,3 +42,3 @@
         Text("Total 246k tokens · price not configured").font(.caption).foregroundStyle(.secondary)
-      }.id("E6")
+      }.id("E6").callout(6)
       VStack(alignment: .leading, spacing: 4) {
@@ -47,3 +47,3 @@
         Text("ana · Developer · 1 h ago · Batch accepted").font(.caption)
-      }.id("E4")
+      }.id("E4").callout(4)
     }.padding(10)
```
