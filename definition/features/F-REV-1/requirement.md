---
id: F-REV-1
title: Review a work item once, by requirement
status: active
version: 0.2.0
rev: 0
page: FEAT.REV
slot: features
order: 5
source: [SRC-2#UC-REV-01, SRC-2#UC-REV-02, SRC-2#UC-REV-05, SRC-2#UC-REV-06, SRC-2#UC-REV-08, SRC-2#UC-REV-12]
requires: [F-SUITE-1]
hash: 8defc3644697
---

G1: A reviewer judges the changes of a work item once, grouped by the requirement they implement, and approves or withholds approval on that basis.
C1: The changes of a work item are grouped by requirement, file and symbol; changes that trace to no requirement are shown apart.
C2: The notes a reviewer needs are gathered in reading order, with a draft primer where the vault has a gap.
C3: The diff behind any change, requirement or issue opens in one step: against the base, against the reviewed hash, or against the last review.
C4: After a correction, only what changed since the last review is shown for review.
C5: Approval is a person's decision recorded against the exact tree reviewed; the work item merges only when the merged tree matches.
C6: An architect can waive a review with a reason that is listed in the release.
AC1: Every changed file of the work item appears under a requirement or in the untraced group, and no change is in both (UC-1).
AC2: Opening a diff from any change shows the same lines the review shows (UC-4).
AC3: The delta view shows only changes made after the last review, and says so when none were made (UC-3).
AC4: Approval records the reviewed tree hash, the role and the alias; an agent cannot approve (UC-2).
AC5: If the work item's tree differs from the reviewed hash at the time of approval or merge, the person is warned and the review is reopened (UC-2).
AC6: A waiver without a reason is refused (UC-2).
A1: F-SUITE-1
N1: The plugins have no review-map or review-pack client commands; the review-packer agent writes the pack and the app reads it (UXQ-1).
