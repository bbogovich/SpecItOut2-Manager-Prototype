---
id: UC-TRC-03
title: Find coverage gaps
status: active
version: 0.1.0
rev: 0
maturity: draft
area: TRC
persona: [PER-ARC, PER-SM, PER-SOLO]
serves: [F-TRC-2]
realizes: [F-TRC-2.UC-1]
satisfies: [F-TRC-2.AC1]
screens: [SCR-TRC-02]
source: [SRC-2#UC-TRC-03]
hash: 50063c7486a2
pins: [definition@0.2.0]
---

G1: Find what is not covered: requirements with no test, features with no design, issues with no governing requirement.
P1: A project with a definition or specification tier.
T1: The person opens Trace, Gaps (SCR-TRC-02), or clicks a gap count in a report.
S1: The Gaps list shows, per kind, the items that lack coverage with their owner and age (SCR-TRC-02).
S2: The person filters by kind, area or owner and selects an item; the inspector shows what it lacks and what would cover it.
S3: The person chooses Open in <app> to add a design, a test case or a requirement, or Accept gap with a reason.
X1: S1 — no gaps → "Every requirement has a test case" with the date checked.
X2: S3 — Accept gap → the reason is posted as a comment on the item's issue; the gap is listed as "accepted" and no longer counted.
O1: Accepting a gap records the person, the reason and the date on the issue.
K1: Accepting a gap is a person's decision.
W1: `sio-docs coverage --tier specification` and `sio-docs coverage --tier design` warn about uncovered items.
