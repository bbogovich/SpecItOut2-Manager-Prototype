---
id: A-CORE-2
title: Plugin client adapter
status: active
version: 0.2.0
rev: 0
page: ARCH
slot: elements
order: 2
requires: [A-CORE-1]
realizes: [F-SUITE-5]
source: [SRC-3#s10]
hash: 3baf37f80865
---

C1: The client adapter SHALL perform every read and write of project state by running the plugins' clients (sio, vio, sio-docs, vio-docs, sio-vault, sio-cost, vio-cost, sio-delegate) as child processes in the project's folder.
C2: The client adapter SHALL resolve each client from the plugin release the project enables and SHALL refuse to call a client of the other plugin for that project.
C3: The client adapter SHALL pass `--actor human:<alias>` and the acting role on every write a person makes.
C4: When a client exits non-zero or prints output that does not parse as expected, the client adapter SHALL report the command, its exit status and its output, and SHALL NOT infer a result.
C5: The client adapter SHALL NOT write any file in a project except through a client.
V1: A recorded run of the apps' writes against a fixture project shows only client invocations, each with the acting person.
