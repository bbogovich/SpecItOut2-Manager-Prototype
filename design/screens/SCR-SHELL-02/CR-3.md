---
id: SCR-SHELL-02.CR-3
target: SCR-SHELL-02
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: drawn as the sidebar list, counts at the row end; numbered markers for its elements"
pins: [definition@0.2.0]
from: 160a25307dd4
to: 9cd2d4a0431f
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -4,39 +4,46 @@
 
-HStack(alignment: .top, spacing: 24) {
-VStack(alignment: .leading, spacing: 10) {
-  Label("Inbox", systemImage: "tray").badge(3).id("E1").callout(1, alignment: .topTrailing)
-  Label("Activity", systemImage: "bell").badge(4).id("E2").callout(2, alignment: .topTrailing)
-  VStack(alignment: .leading, spacing: 4) {
-    Text("PRODUCTS").font(.caption).foregroundStyle(.secondary)
-    Label("CallSheet", systemImage: "shippingbox")
-    Label("  Definition 0.4.0", systemImage: "doc.text").badge(1)
-    Label("  Design 0.3.1", systemImage: "square.on.square")
-    Label("  Specification 1.2.0", systemImage: "list.bullet.rectangle")
-    Label("  CallSheet-macOS · pin 1.2.0", systemImage: "hammer").badge(2)
-  }.id("E3").callout(3, alignment: .topTrailing)
-  VStack(alignment: .leading, spacing: 4) {
-    Text("PROTOTYPES").font(.caption).foregroundStyle(.secondary)
-    Label("ShotList-Prototype", systemImage: "bolt.horizontal").badge(1)
-    Label("RunOfShow-Prototype", systemImage: "bolt.horizontal")
-  }.id("E4").callout(4, alignment: .topTrailing)
-  VStack(alignment: .leading, spacing: 4) {
-    Text("AGENTS").font(.caption).foregroundStyle(.secondary)
-    SessionRow(name: "Implementer · working", task: "#41", state: "working")
-    SessionRow(name: "Run · waiting for you", task: "needs answer", state: "waiting")
-    SessionRow(name: "Reviewer · idle", task: "", state: "idle")
-  }.id("E5").callout(5, alignment: .topTrailing)
-  VStack(alignment: .leading, spacing: 4) {
-    Text("LIBRARY").font(.caption).foregroundStyle(.secondary)
-    Label("Docs", systemImage: "book")
-    Label("Vault", systemImage: "lightbulb")
-    Label("Reports", systemImage: "chart.bar")
-  }.id("E6").callout(6, alignment: .topTrailing)
+HStack(alignment: .top, spacing: 32) {
+  List(selection: "Inbox") {
+    Section("Workspace") {
+      Label("Inbox", systemImage: "tray").badge(3).id("E1").callout(1)
+      Label("Activity", systemImage: "bell").badge(4).id("E2").callout(2)
+    }
+    Section("Products") {
+      Label("CallSheet", systemImage: "shippingbox").id("E3").callout(3)
+      Label("  Definition 0.4.0", systemImage: "doc.text").badge(1)
+      Label("  Design 0.3.1", systemImage: "square.on.square")
+      Label("  Specification 1.2.0", systemImage: "list.bullet.rectangle")
+      Label("  CallSheet-macOS · pin 1.2.0", systemImage: "hammer").badge(2)
+    }
+    Section("Prototypes") {
+      Label("ShotList-Prototype", systemImage: "bolt.horizontal").badge(1).id("E4").callout(4)
+      Label("RunOfShow-Prototype", systemImage: "bolt.horizontal")
+    }
+    Section("Agents") {
+      SessionRow(name: "Implementer · working", task: "#41", state: "working").id("E5").callout(5)
+      SessionRow(name: "Run · waiting for you", task: "needs answer", state: "waiting")
+      SessionRow(name: "Reviewer · idle", task: "", state: "idle")
+    }
+    Section("Library") {
+      Label("Docs", systemImage: "book").id("E6").callout(6)
+      Label("Vault", systemImage: "lightbulb")
+      Label("Reports", systemImage: "chart.bar")
+    }
+  }
+  .listStyle(.sidebar)
+  .frame(width: 280)
+  VStack(alignment: .leading, spacing: 8) {
+    Text("In BuildItOut the same sidebar dims what the app does not work on").font(.caption).foregroundStyle(.secondary)
+    List {
+      Section("Products") {
+        Label("CallSheet-macOS", systemImage: "hammer").badge(2)
+      }
+      Section("Prototypes") {
+        Label("ShotList-Prototype · Open in VibeItOut", systemImage: "bolt.horizontal").foregroundStyle(.secondary)
+      }
+    }
+    .listStyle(.sidebar)
+  }
+  .frame(width: 300)
 }
-.padding(12).frame(width: 260)
-VStack(alignment: .leading, spacing: 10) {
-  Text("In BuildItOut the same sidebar dims what the app does not work on").font(.caption).foregroundStyle(.secondary)
-  Label("CallSheet-macOS", systemImage: "hammer").badge(2)
-  Label("ShotList-Prototype · Open in VibeItOut", systemImage: "bolt.horizontal").foregroundStyle(.secondary)
-}
-.padding(12).frame(width: 300)
-}
+.padding(12)
```
