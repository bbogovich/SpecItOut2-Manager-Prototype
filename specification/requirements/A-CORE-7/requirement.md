---
id: A-CORE-7
title: C interface and conformance tests
status: active
version: 0.2.0
rev: 0
page: ARCH
slot: elements
order: 7
requires: [A-CORE-1]
realizes: [F-SUITE-6]
hash: 19ea301d7eff
---

C1: The C interface SHALL expose the core through opaque handles, plain C types and JSON strings, with explicit ownership of every returned buffer.
C2: The C interface SHALL deliver change notifications through a callback the platform app registers, on a thread the core names.
C3: A conformance test suite SHALL exercise the C interface with fixture projects and SHALL run in every platform's build.
V1: The conformance suite passes in the Swift package build and the CMake build.
