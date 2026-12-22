---
id: SCR-SESS-02.CR-1
target: SCR-SESS-02
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: 302c1ff4d917
to: f02f685448f7
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -2,3 +2,3 @@
 import "sio/shell"
-@Screen(title: "Agents and session detail — SpecItOut", id: "SCR-SESS-02", device: .desktop, chrome: "none")
+@Screen(title: "Agents and session detail — SpecItOut", id: "SCR-SESS-02", device: .desktop, chrome: "macos")
 
@@ -14,5 +14,5 @@
     }
-    .id("E1")
+    .id("E1").callout(1)
     HStack { Button("Show", systemImage: "arrow.right").buttonStyle(.borderedProminent); Button("Stop", systemImage: "stop.fill"); Button("Transcript", systemImage: "doc.text"); Spacer(); Text("Hosted by VibeItOut · started 14:02 · hooks reporting").font(.caption).foregroundStyle(.secondary) }
-    .id("E3")
+    .id("E3").callout(3)
   }
@@ -28,3 +28,3 @@
   }
-  .padding(10).frame(width: 300).id("E2")
+  .padding(10).frame(width: 300).id("E2").callout(2)
 } terminal: {
```
