---
id: SCR-COR-01.CR-1
target: SCR-COR-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: 2403a5640a57
to: c08b61dca8de
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -2,3 +2,3 @@
 import "sio/shell"
-@Screen(title: "Bug triage and diagnosis — BuildItOut", id: "SCR-COR-01", device: .desktop, chrome: "none")
+@Screen(title: "Bug triage and diagnosis — BuildItOut", id: "SCR-COR-01", device: .desktop, chrome: "macos")
 
@@ -16,3 +16,3 @@
       }
-    }.padding(10).frame(width: 300).id("E1")
+    }.padding(10).frame(width: 300).id("E1").callout(1)
     VStack(alignment: .leading, spacing: 8) {
@@ -22,3 +22,3 @@
       HStack { Chip("reopen-camera-blank.png"); Chip("run-0412.log") }
-    }.padding(10).frame(maxWidth: .infinity).id("E2")
+    }.padding(10).frame(maxWidth: .infinity).id("E2").callout(2)
   }
@@ -31,3 +31,3 @@
       HStack { Button("Confirm").buttonStyle(.borderedProminent); Button("Reject…"); Button("Triage with agent") }
-    }.id("E3")
+    }.id("E3").callout(3)
     VStack(alignment: .leading, spacing: 4) {
@@ -35,4 +35,4 @@
       Text("None yet.").font(.caption).foregroundStyle(.secondary)
-    }.id("E4")
-    Button("Diagnose…").buttonStyle(.borderedProminent).id("E5")
+    }.id("E4").callout(4)
+    Button("Diagnose…").buttonStyle(.borderedProminent).id("E5").callout(5)
   }.padding(10).frame(width: 300)
```
