---
id: UC-COR-02
title: Record a diagnosis
status: active
version: 0.1.0
rev: 0
maturity: draft
area: COR
persona: [PER-DEV]
serves: [F-COR-1]
realizes: [F-COR-1.UC-2]
satisfies: [F-COR-1.AC2, F-COR-1.AC3]
source: [SRC-2#UC-COR-02]
actors: [agent]
screens: [SCR-COR-01, DLG-COR-01]
flow: FL-COR-01
hash: 327dc2c7b0fb
pins: [definition@0.2.0]
---

G1: Name the layer at fault for a bug, with the analysis and the requirements involved, so that the right place is corrected.
P1: A bug is confirmed and at triage.
T1: The person clicks Diagnose… on the bug (SCR-COR-01).
S1: The sheet opens (DLG-COR-01) with five choices for the layer at fault: code, specification, architecture, design, definition; and the bug's trace.
S2: The person may click Suggest; an agent drafts a layer and analysis from the trace and the code, marked as a draft.
S3: The person writes the analysis and picks the requirements the bug violates or exposes with the requirement picker.
S4: Record diagnosis is enabled when a layer, an analysis and at least one requirement are present.
S5: For the code layer the person clicks Record diagnosis; the app adds the analysis as a comment and sets the label diagnosed.
S6: The bug's next action becomes Make ready; when the person makes it ready it joins the queue as an implementation issue (SCR-IMPL-01).
S7: For any other layer the app adds the analysis as a comment and the bug's next action becomes Raise correction (UC-COR-03).
X1: S4 — no requirement is chosen → the button is disabled and the hover says 'Cite the requirement involved'.
X2: S1 — the project has no tier for a layer (no design tier) → that layer is disabled with the reason.
X3: S5 — the label changed meanwhile (someone else diagnosed it) → the sheet shows their diagnosis and the person decides whether to replace it (PAT-9).
O1: An analysis comment and the layer on the bug; label diagnosed for the code layer. The spec references of the bug include the chosen requirements.
K1: A diagnosis is the developer's decision; an agent's suggestion is only a draft until the person records it.
W1: `sio issues edit <n> --spec-ref R-…`, `sio issues comment <n> --body-file analysis.md`, `sio issues label <n> --set diagnosed`; `sio correct file` for an upstream layer.
