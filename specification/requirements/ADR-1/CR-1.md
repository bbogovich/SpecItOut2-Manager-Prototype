---
id: ADR-1.CR-1
target: ADR-1
kind: editorial
version: 0.2.1
date: 2026-12-21
summary: Qt over Electron confirmed by the developer; the earlier Electron/Avalonia direction (P52) is replaced
from: 24f0b32fcc29
to: 3bb38068fb6b
---

## Clauses

(none)

## Files

```diff
--- a/prose.md
+++ b/prose.md
@@ -7,5 +7,5 @@
 **Alternatives.** The earlier direction (P52, October 2026) was to build an Electron app and a .NET
-(Avalonia) app in parallel for Windows and Linux and keep the better one. This decision replaces it,
-pending the developer's confirmation, because a Qt app can share the C++ core with the Mac apps while
-neither Electron nor Avalonia can. Electron with a Node core: rejected (two languages, large downloads,
+(Avalonia) app in parallel for Windows and Linux and keep the better one. The developer confirmed
+on 2026-12-21 that this decision replaces it: Qt builds are proving effective in HackCAD, and a Qt app
+can share the C++ core with the Mac apps while neither Electron nor Avalonia can. Electron with a Node core: rejected (two languages, large downloads,
 dependency sprawl). .NET with Avalonia: small and well suited to Linux, but it would need the core
```
