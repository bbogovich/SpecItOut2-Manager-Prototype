---
id: APP-8
title: Role defaults
status: active
version: 0.1.0
rev: 0
maturity: draft
serves: [F-SUITE-1, F-SUITE-2]
source: [SRC-2#information-architecture]
hash: ccb6aef1a8d6
pins: [definition@0.2.0]
---

R1: The roles a person holds come from the project (sdd.json roles, matched by the person's alias); Acting as lists only those roles and is hidden when there is one.
R2: Product Owner — SpecItOut, Define; inbox: features and change requests to approve, designs to approve, acceptance, release.
R3: UX Designer — MockItOut, Features; inbox: design issues, suspect designs, reviewer reports.
R4: Architect — ArchItOut, Queue; inbox: verdicts, architect reviews, specification change sets, spec-ready, code reviews to waive.
R5: Spec Maintainer — SpecItOut, Specify; inbox: incoming requirements, clarifications, change sets to prepare.
R6: Developer — BuildItOut, Queue; inbox: dry runs, batches, questions from agents, code reviews (as Reviewer), bugs, verified issues to sign off.
R7: QA Tester — BuildItOut, Verify; inbox: verification items ready to run.
R8: Prototyper — VibeItOut, Run; inbox: parked questions, failed runs, audits due.
R9: Workspace owner — SpecItOut, Inbox; inbox: setup problems, plugin mismatches, sync conflicts.
