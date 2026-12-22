---
id: SCR-SHELL-02.CR-2
target: SCR-SHELL-02
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: 913f922afe6f
to: 160a25307dd4
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -6,4 +6,4 @@
 VStack(alignment: .leading, spacing: 10) {
-  Label("Inbox", systemImage: "tray").badge(3).id("E1").callout(1)
-  Label("Activity", systemImage: "bell").badge(4).id("E2").callout(2)
+  Label("Inbox", systemImage: "tray").badge(3).id("E1").callout(1, alignment: .topTrailing)
+  Label("Activity", systemImage: "bell").badge(4).id("E2").callout(2, alignment: .topTrailing)
   VStack(alignment: .leading, spacing: 4) {
@@ -15,3 +15,3 @@
     Label("  CallSheet-macOS · pin 1.2.0", systemImage: "hammer").badge(2)
-  }.id("E3").callout(3)
+  }.id("E3").callout(3, alignment: .topTrailing)
   VStack(alignment: .leading, spacing: 4) {
@@ -20,3 +20,3 @@
     Label("RunOfShow-Prototype", systemImage: "bolt.horizontal")
-  }.id("E4").callout(4)
+  }.id("E4").callout(4, alignment: .topTrailing)
   VStack(alignment: .leading, spacing: 4) {
@@ -26,3 +26,3 @@
     SessionRow(name: "Reviewer · idle", task: "", state: "idle")
-  }.id("E5").callout(5)
+  }.id("E5").callout(5, alignment: .topTrailing)
   VStack(alignment: .leading, spacing: 4) {
@@ -32,3 +32,3 @@
     Label("Reports", systemImage: "chart.bar")
-  }.id("E6").callout(6)
+  }.id("E6").callout(6, alignment: .topTrailing)
 }
```
