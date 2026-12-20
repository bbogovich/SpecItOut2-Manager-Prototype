---
id: A-CORE-1
title: Suite core library
status: active
version: 0.2.0
rev: 0
page: ARCH
slot: elements
order: 1
source: [SRC-1, SRC-8#core-ui-split]
realizes: [F-SUITE-5, F-SUITE-6]
hash: 5ffe4994bc75
---

C1: The suite core SHALL hold every behaviour that does not depend on the platform: the workspace, project discovery, plugin-client calls, derived status, the inbox, trace queries, annotation anchoring and agent-session state.
C2: The suite core SHALL be written in C++20 with no dependency on Qt, AppKit or SwiftUI, and SHALL expose a C interface (A-CORE-7) that the platform apps call.
C3: The suite core SHALL have no third-party dependencies beyond the C++ standard library and the platform's own SDK, except those recorded in an ADR.
C4: The suite core SHALL be built by Swift Package Manager as a C++ target for the macOS apps and by CMake for the Qt apps, from the same sources.
V1: A test suite run against the C interface passes on macOS and Linux with the same inputs and the same outputs.
