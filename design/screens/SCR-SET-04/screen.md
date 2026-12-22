---
id: SCR-SET-04
title: "Project settings: roles, identities, pins"
status: active
version: 0.1.2
rev: 3
maturity: draft
area: SET
kind: Sheet
serves: [F-SET-4, F-INIT-2]
satisfies: [F-SET-4.AC1, F-SET-4.AC3, F-SET-4.AC4, F-SET-4.AC5, F-INIT-2.AC3, F-INIT-2.AC4, F-INIT-2.AC5]
uses: [PAT-3]
over: SCR-SET-02
source: [SRC-2#SCR-SET-04]
hash: 9626d8a41745
pins: [definition@0.2.0]
refs: [SCR-SET-02, UC-SET-12]
---

E1: Roles | `roles` of the project's `sdd.json` | a row per role with handle chips; Add chooses from the organization's aliases; a chip's remove button removes the handle
E2: Pins | `upstream` pins of the project and the latest released version of each upstream tier | pinned version, latest version and Move pin…; the version list is the upstream's released versions
E3: Pin effect | the change between the two versions and the suspect count | shown when a version is chosen; Move pin is disabled while it computes
E4: Documentation audience | `docs` audience of the project | public, internal or public-site; public is refused for a private repository with the reason
E5: Change preview | the diff of `sdd.json` | read-only; updates as the controls change; this is what Save writes
E6: Save and commit | the diff | writes `sdd.json` and commits with the acting alias; Cancel discards
S1: state unchanged: nothing edited → Save is disabled
S2: state backwards pin: the chosen version is older than the pin → the effect line warns and Move pin asks to confirm
S3: state dirty tree: the project has uncommitted changes → Save explains and does not write
I1: entry: Project settings… in the Workspace manager (SCR-SET-02) or from the project's context menu (⌥⌘,); a pin badge in the sidebar opens it on Pins
I2: signed decisions (UC-SET-12) add a Signing section here later
A1: Each chip reads 'ana, Developer, remove'; the diff is available as text to VoiceOver
