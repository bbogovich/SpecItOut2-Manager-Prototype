**Requirement.** One core, native shells.

**Rationale.** Qt can call a C++ core directly; Electron would need the logic again in JavaScript or a
bridge, and brings npm's dependency sprawl. Qt's LGPL is acceptable linked dynamically. The macOS apps stay
SwiftUI (sdd.json: swift, macos, swiftui); Swift Package Manager builds the C++ core as a target.

**Alternatives.** The earlier direction (P52, October 2026) was to build an Electron app and a .NET
(Avalonia) app in parallel for Windows and Linux and keep the better one. The developer confirmed
on 2026-12-21 that this decision replaces it: Qt builds are proving effective in HackCAD, and a Qt app
can share the C++ core with the Mac apps while neither Electron nor Avalonia can. Electron with a Node core: rejected (two languages, large downloads,
dependency sprawl). .NET with Avalonia: small and well suited to Linux, but it would need the core
through P/Invoke and a second UI kit; kept as the fallback if Qt's licensing proves unworkable. Swift on Windows and Linux: rejected (no mature UI toolkit there). Rust core: possible, but C++
matches Qt and the HackCAD precedent.
