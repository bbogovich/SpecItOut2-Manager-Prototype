---
id: UC-VIBE-10
title: Graduate a prototype
status: active
version: 0.1.0
rev: 0
maturity: draft
area: VIBE
persona: [PER-PROTO]
serves: [F-VIBE-6]
realizes: [F-VIBE-6.UC-2]
satisfies: [F-VIBE-6.AC2, F-VIBE-6.AC3, F-VIBE-6.AC4, F-VIBE-6.AC5, F-VIBE-6.AC6]
screens: [DLG-VIBE-02, SCR-VIBE-04]
flow: FL-VIBE-02
source: [SRC-4#14, SRC-4#16, SRC-4#vibe-graduate]
hash: ec77dc37c3dd
pins: [definition@0.2.0]
---

G1: Move a proven prototype into new SpecItOut projects by the person's decision, leaving the prototype frozen and readable.
P1: A prototype is open and not frozen; the run is stopped or the person is ready to stop it.
T1: The person chooses Graduate… in the prototype's menu or in the Health view (SCR-VIBE-04).
S1: The wizard runs the readiness check and lists each condition as passing or failing: clean worktrees, documents check, no suspects or drafts, acceptance criteria, design coverage, test cases, ledger complete, no open questions, health not red (DLG-VIBE-02).
S2: For each failing condition the person fixes it (the wizard links to the Run, Site or Health view) or marks it a known gap with a sentence (DLG-VIBE-02).
S3: The person types why they graduate; the app records it as the graduation decision (DLG-VIBE-02).
S4: The wizard stops the run if it is playing, then asks for confirmation to freeze; freezing tags the code, documents and issues branches and records the health snapshot (DLG-VIBE-02).
S5: The person chooses the names of the target projects, the layout (federated, consolidated or standalone), and for the implementation project its kind, language, platform and framework (DLG-VIBE-02).
S6: The wizard shows the new repositories and files; the person clicks Graduate and confirms; the app creates the SpecItOut projects, enables the specitout plugin in each, records the reference to the prototype, and writes the prototype's documents as sources (DLG-VIBE-02).
S7: The prototype now shows as frozen; the new projects open in SpecItOut, and the implementation project in BuildItOut when installed (APP-7).
X1: S1 — a condition fails and cannot be fixed → graduating is possible with known gaps recorded; the person's decision text names them.
X2: S4 — a worktree has uncommitted changes → freezing is refused until they are committed or discarded.
X3: S6 — a target folder exists → the wizard asks for another name; nothing is created.
X4: S6 — the command fails after freezing → the prototype stays frozen; the wizard offers Retry for the targets only.
O1: A graduation decision source exists; tags `proto-v<def>`, `proto-v<def>-docs`, `proto-v<def>-issues`; new SpecItOut repositories with the `fast-track` preset; the prototype is read-only and is never converted.
K1: The graduation decision is the person's own; no agent confirms it (UXR-VIBE-003).
W1: `vio source add --title "Graduation decision" --text "…"`; `vio graduate --check [--run-tests]`; `vio run stop`; `vio graduate --freeze --known-gap "…" --apply`; `vio graduate --to ShotList --name ShotList --layout federated --impl-kind app --lang swift --platform macos --apply`.
