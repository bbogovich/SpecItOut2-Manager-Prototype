---
id: UXR-SET-001
title: Tokens only in the Keychain
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SET
serves: [F-SET-3]
applies_to: [SCR-SET-03]
source: [SRC-2#UXD-1, SRC-2#UC-SET-05]
hash: 553fd332374d
pins: [definition@0.2.0]
---

C1: A forge or agent token MUST be stored only in the macOS Keychain and be referred to everywhere else by a name (`keychain:<account>`).
C2: A token MUST NOT appear in a repository file, a settings file, a log, a command line, an environment of a visible process, a crash report or an annotation; entry fields for it MUST be secure fields that never show the value again.
C3: A command that needs a token MUST receive it through the Keychain reference or a short-lived environment of the child process only.
V1: After saving a token, search the repositories of the workspace, `~/.claude/specitout.json`, the app's logs and `ps` output for the token text; it MUST not be found.
V2: Revoke the token on the forge; the app MUST report the failing account and command and MUST NOT fall back silently.
