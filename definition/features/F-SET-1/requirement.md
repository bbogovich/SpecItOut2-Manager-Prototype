---
id: F-SET-1
title: Check and fix the machine's prerequisites
status: active
version: 0.2.0
rev: 0
page: FEAT.SET
slot: features
order: 1
source: [SRC-2#UC-SET-01, SRC-11]
requires: [F-SUITE-1]
hash: a6eac1caea69
---

G1: A person who installs the suite learns at once what is missing on this machine and fixes it without leaving the app.
C1: The suite checks the tools it depends on: git, the agent CLI, python, the three plugins (SpecItOut, SIO-Vault, VibeItOut), the plugin clients (`sio`, `sio-docs`, `vio`, `vio-docs`, `sio-vault`, `sio-cost`, `sio-delegate`, `sio-policy`) and the configured vault.
C2: Each prerequisite has a state (ok, missing, outdated, misconfigured), the version found and the reason it is needed.
C3: For every prerequisite that is not ok the suite shows the exact command or settings change that fixes it, and runs it only when the person agrees.
C4: A missing prerequisite blocks only the functions that need it; the rest of the suite stays usable and says what is unavailable and why.
C5: The check runs at first launch, on request and whenever an app starts after a plugin release changed.
AC1: Every prerequisite named in C1 appears with a state and the version found (UC-1).
AC2: For each prerequisite that is not ok, the exact fix is shown before anything runs, and nothing is installed or changed without the person's agreement (UC-1).
AC3: After a fix, the prerequisite is checked again and turns ok without restarting the app (UC-1).
AC4: With the vault missing or unreachable, projects still open; functions that use the vault say why they are unavailable (UC-1).
AC5: A plugin enabled at user level instead of per project is reported as a problem with the settings change that corrects it (UC-1).
A1: F-SUITE-1
N1: The plugins have no `sio doctor` command yet; the checks are composed from `--version`, `sio env` and the settings files (UXQ-1).
N2: Plugins are enabled per project, never globally (the person's global instructions); the first-launch check therefore looks at the marketplace registration, not at a global enable.
