---
id: UC-INIT-03
title: Review and confirm the initialization dry run
status: active
version: 0.1.0
rev: 0
maturity: draft
area: INIT
persona: [PER-DEV]
actors: [project-initializer agent]
serves: [F-INIT-1]
realizes: [F-INIT-1.UC-2]
satisfies: [F-INIT-1.AC1, F-INIT-1.AC2, F-INIT-1.AC4]
screens: [SCR-INIT-01, DLG-GATE-01]
source: [SRC-2#UC-INIT-03]
hash: 7261325edea9
pins: [definition@0.2.0]
---

G1: See every file, branch and queue that initialization would create and confirm it.
P1: The wizard has the answers it needs and the dry run has run (UC-INIT-01 or UC-INIT-02).
T1: The wizard reaches its Plan step (SCR-INIT-01).
S1: The plan lists repositories as groups; each shows its folder, branches (main, docs, issues), files to create, manifests (`sdd.json`, `docs.json`) and the issue queue (SCR-INIT-01).
S2: Warnings are listed first: existing folders, a non-empty folder, a name that conflicts (SCR-INIT-01).
S3: The person opens a file in the plan to see its content as it will be written (SCR-INIT-01).
S4: The person clicks Confirm and apply…; the gate sheet opens with the plan summary as its evidence (DLG-GATE-01).
S5: The person decides Confirm; the apply starts (SCR-INIT-01).
X1: S1 — the person wants a different layout → Back returns to step 1; the plan is recomputed.
X2: S4 — the person clicks Cancel → nothing is written; the answers are kept for the next try.
X3: S2 — a warning is an error → Confirm stays disabled and the error says what to change.
O1: The plan was decided by a person; the decision is recorded with `--actor human:<alias>` and the time; the apply creates exactly what was listed.
K1: This is the Initialize gate: only a person confirms it (UXR-INIT-001, UXR-GEN-003).
W1: Run `sio init …` without `--apply`, read the plan, then run it again with `--apply`.
