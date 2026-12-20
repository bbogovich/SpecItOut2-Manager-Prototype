---
id: UC-INIT-01
title: Initialize a new product
status: active
version: 0.1.0
rev: 0
maturity: draft
area: INIT
persona: [PER-SOLO]
actors: [project-initializer agent]
serves: [F-INIT-1]
realizes: [F-INIT-1.UC-1]
satisfies: [F-INIT-1.AC1, F-INIT-1.AC2, F-INIT-1.AC3, F-INIT-1.AC5, F-INIT-1.AC6]
screens: [SCR-INIT-01, DLG-GATE-01]
flow: FL-INIT-01
source: [SRC-2#UC-INIT-01]
hash: e3641779cd44
pins: [definition@0.2.0]
---

G1: Answer the initialization questions and place the product's definition, design, specification and implementation in the layout that fits, then start working.
P1: The prerequisites are ok; a folder exists where the product's repositories go.
T1: The person chooses File > New Product… or Initialize in the Workspace manager (SCR-INIT-01).
S1: Step 1, Product and layout: the person types the product name and the target folder and chooses federated, consolidated or standalone; the sheet explains each in one line and shows the repositories it would make (SCR-INIT-01).
S2: Step 2: for a product with an implementation, the person gives its kind, language, platform and template (UC-INIT-02); otherwise leaves it out (SCR-INIT-01).
S3: Step 3: the person chooses the design tier: yes, no, or automatic; automatic creates it when the product has a user interface (SCR-INIT-01).
S4: Step 4, Plan: the app runs the dry run and lists the files, branches, queues and manifests per repository, with warnings (SCR-INIT-01).
S5: The person reviews the plan and confirms it (UC-INIT-03, DLG-GATE-01).
S6: Progress shows each repository as it is created; the new projects appear in the workspace sidebar (SCR-INIT-01).
S7: Forge step: the person chooses Create repositories on GitHub, Connect existing, or Stay local; creating shows owner, name and visibility per repository (SCR-INIT-01, UC-SET-05).
S8: Done: the window offers Open definition, Open the implementation project, or Close (SCR-INIT-01).
X1: S1 — the target folder already holds a repository with `.specitout/sdd.json` → the step names it and offers Add to workspace instead (UC-SET-03).
X2: S4 — the dry run reports an error (a name is invalid, a branch exists) → the plan shows it in red and Confirm stays disabled; Back changes the answers.
X3: S6 — a step fails → the window lists what was created and what was not, with Retry from this step and Show log (DLG-CMN-04).
X4: S7 — no forge account → the step offers Add account (UC-SET-05) or Stay local; the choice can be changed later.
O1: The repositories, branches, manifests and issue queues exist as planned; each new project is in the workspace with the plugin its kind requires; the confirmation is recorded.
K1: Initialization is gated by the person's confirmation of the dry run (DLG-GATE-01); an agent runs the apply only after it.
W1: `sio init --name CallSheet --layout federated --dir ~/Projects/CallSheet --design auto` (dry run) then the same with `--apply`; the forge step is `sio issues forge --create github …`.
