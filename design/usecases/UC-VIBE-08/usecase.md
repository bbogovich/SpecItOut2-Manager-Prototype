---
id: UC-VIBE-08
title: Check health and run an audit
status: active
version: 0.1.0
rev: 0
maturity: draft
area: VIBE
persona: [PER-PROTO]
actors: [vibe-audit auditors, code-auditor agent]
serves: [F-VIBE-3, F-VIBE-6]
realizes: [F-VIBE-3.UC-2, F-VIBE-6.UC-1]
satisfies: [F-VIBE-3.AC7, F-VIBE-6.AC1]
screens: [SCR-VIBE-04, SCR-VIBE-01]
source: [SRC-4#16, SRC-4#vibe-audit]
hash: 3e5b8f9683d6
pins: [definition@0.2.0]
---

G1: Know whether the code is healthy and whether an audit is due, and run the audit when it is.
P1: A prototype is open; at least one issue has been completed or the person asks.
T1: The health chip in the Run view, or the Health view (⌘4).
S1: The view shows overall status, code status (green, yellow or red), whether an audit is due and since how many issues, and the files changed most often (SCR-VIBE-04).
S2: The person clicks Run tests; the view shows the result and updates the status (SCR-VIBE-04).
S3: When an audit is due, a banner offers Run audit; the person confirms the audit issue's title (SCR-VIBE-04).
S4: The app starts a chat-style audit session running the `vibe-audit` skill; the auditors correct the definition, design, specification and site, and the code-auditor files refactor issues, which are queued with high priority (SCR-VIBE-04, SCR-SESS-01).
S5: When the audit is finished, the app marks it done; the health view shows "audit done, 0 since audit" (SCR-VIBE-04).
X1: S1 — code status is red → the banner says why and features are held back (UC-VIBE-04 X1); Run audit is offered with the refactor issues it would queue.
X2: S4 — a document correction fails the check → the audit session stays open for the person; the audit is not marked done.
O1: One audit issue is closed; refactor issues exist at ready; the health record carries the new audit mark.
K1: No gate.
W1: `vio health` (JSON: status, code_status, audit_due, since_audit, churn_hot), `vio health --run-tests`; the `vibe-audit` skill; then `vio health --mark-audit`.
