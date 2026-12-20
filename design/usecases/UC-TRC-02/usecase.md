---
id: UC-TRC-02
title: Trace code back to its reason
status: active
version: 0.1.0
rev: 0
maturity: draft
area: TRC
persona: [PER-DEV, PER-QA, PER-ARC]
serves: [F-TRC-1]
realizes: [F-TRC-1.UC-2]
satisfies: [F-TRC-1.AC2, F-TRC-1.AC3]
screens: [SCR-TRC-01]
source: [SRC-2#UC-TRC-02]
hash: 5ed24419f393
pins: [definition@0.2.0]
---

G1: From a file, symbol or commit, find the requirement, design and feature that explain it.
P1: An implementation project with commits that cite requirements.
T1: The person drops a file onto Trace, pastes a path or symbol into the trace's search field, or chooses Trace to requirement on a file in an issue's changes (SCR-TRC-01).
S1: The app finds the commits that touch the file (`git log --follow`) and reads their trailers (`Spec-Ref`, `Issue`).
S2: The trace shows the file in the middle with the commits, their issues and the requirements they cite to its left, and those requirements' designs and feature further left.
S3: The person opens any item; the inspector shows it with its wording at the version the commit cited and the current wording.
X1: S1 — the file has commits without trailers → they are listed as "no requirement cited" and counted as a gap (UC-TRC-03).
X2: S2 — the cited requirement changed since → the link shows "cited 1.1.0, now 1.3.0" and is a suspect (UC-TRC-04).
O1: Nothing is written.
K1: None.
W1: `git log --follow -- <file>`; read the `Spec-Ref:` trailers; `sio-docs show R-CAL-004`.
