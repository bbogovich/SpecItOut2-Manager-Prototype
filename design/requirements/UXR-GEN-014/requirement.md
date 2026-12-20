---
id: UXR-GEN-014
title: No secrets in repositories
status: active
version: 0.1.0
rev: 0
maturity: draft
area: GEN
serves: [F-GEN-1]
source: [SRC-2#UXR-GEN-014]
hash: 0980db20957b
pins: [definition@0.2.0]
---

C1: Tokens MUST be kept in the Keychain and referenced as `keychain:<alias>`; the apps MUST write only aliases, never names or e-mail addresses, into repositories.
V1: Search a project's repositories after a session for tokens and e-mail addresses; none is found.
