---
id: SCR-VIBE-04
title: Health and audit
status: active
version: 0.1.2
rev: 3
maturity: draft
area: VIBE
kind: View
serves: [F-VIBE-3, F-VIBE-6]
satisfies: [F-VIBE-3.AC7, F-VIBE-6.AC1]
uses: [APP-3, ST-7]
source: [SRC-4#16, SRC-4#vibe-audit]
hash: 9d955b4baa53
pins: [definition@0.2.0]
refs: [DLG-VIBE-02]
---

E1: Status | overall status, code status and audit due with the count since the last audit | read-only; Run tests updates it
E2: Hot spots | files changed in most recent issues | click opens the file in a code view; no edit action
E3: Run audit | the audit that would run and the refactors it would queue | starts the audit session; disabled while the run is playing a feature
E4: Advice | the health check's advice | read-only
S1: state red: code status red → banner "Features are held back" with Continue anyway and the refactor issues that would clear it
S2: state frozen: graduated → the health snapshot taken at freezing, read-only
I1: entry: ⌘4, or the health chip in the Run view
I2: Graduate… opens the wizard (DLG-VIBE-02)
A1: Status colours are also written as words
