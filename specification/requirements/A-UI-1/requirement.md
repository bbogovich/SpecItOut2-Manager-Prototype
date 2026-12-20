---
id: A-UI-1
title: macOS apps and UI kit
status: active
version: 0.2.0
rev: 0
page: ARCH
slot: elements
order: 8
requires: [A-CORE-7]
realizes: [F-SUITE-1]
hash: e24be15d3569
---

C1: The macOS apps SHALL be SwiftUI apps, with AppKit only where SwiftUI lacks a control, sharing one Swift package (the UI kit) for the shared parts of every window (APP-6).
C2: The UI kit SHALL wrap the C interface in Swift types and observable models.
C3: The UI kit SHALL embed terminals with SwiftTerm and web content with WKWebView.
V1: The five apps link the same UI kit package; none re-implements a shared part.
