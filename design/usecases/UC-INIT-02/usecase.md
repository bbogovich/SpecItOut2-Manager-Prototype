---
id: UC-INIT-02
title: Initialize an implementation project
status: active
version: 0.1.0
rev: 0
maturity: draft
area: INIT
persona: [PER-DEV]
actors: [project-initializer agent]
serves: [F-INIT-2]
realizes: [F-INIT-2.UC-1]
satisfies: [F-INIT-2.AC1, F-INIT-2.AC2]
screens: [SCR-INIT-01]
source: [SRC-2#UC-INIT-02]
hash: 30b92cff8b81
pins: [definition@0.2.0]
---

G1: Describe an implementation project and start it from the template that fits.
P1: A specification project exists, or is being created with the product (UC-INIT-01).
T1: The person chooses File > New Implementation Project, or the second step of the product wizard (SCR-INIT-01).
S1: The person chooses the kind (app, library, cli, service, other) and types the language, platforms, framework, targets and dependencies (SCR-INIT-01).
S2: The Templates list shows each matching template with the reason it matches (kind, language, platform); the person selects one or None (SCR-INIT-01).
S3: The summary lists the implementation profiles (impl-*) that will be added with the template (SCR-INIT-01).
S4: The person continues to the plan and confirms it (UC-INIT-03).
S5: The person chooses the specification and version the project pins to (UC-INIT-06) (SCR-INIT-01).
X1: S2 — no template matches → the list says so and offers Start without a template and Show all templates.
X2: S2 — the person changes the platform → the list refreshes and the previous choice stays selected if it still matches.
X3: S1 — the language has no profile → the summary notes that only the generic profile applies.
O1: The implementation project exists with the chosen template and profiles, a pin to the specification, and an entry in the workspace.
W1: `sio templates match --kind app --platform macos --language swift`, then `sio init --name CallSheet-macOS --layout standalone --dir … --impl-kind app --lang swift --platform macos --template <id>` (dry run) and `--apply`.
