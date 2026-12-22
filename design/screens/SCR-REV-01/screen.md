---
id: SCR-REV-01
title: "Review: change map"
status: active
version: 0.1.2
rev: 2
maturity: draft
area: REV
kind: View
serves: [F-REV-1, F-REV-2]
satisfies: [F-REV-1.AC1, F-REV-1.AC2, F-REV-1.AC4, F-REV-1.AC5]
uses: [PAT-1, PAT-3, PAT-9, APP-2]
source: [SRC-2#SCR-REV-01]
hash: 921d9b21882e
pins: [definition@0.2.0]
refs: [DLG-CMN-02, DLG-GATE-01, DLG-REV-01, DLG-SESS-01, R-CAL-004, SCR-REV-02, SCR-REV-03, UXR-REV-001]
---

E1: Work items to review | work items with issues at in-review | each row shows the work item chip, its issue count, requirements and age; a work item with unfinished issues is marked 'not ready'
E2: Change map | the review pack of the selected work item | one group per requirement with its title and acceptance criteria, then files, then symbols with added and removed line counts; each node has Open diff, Ask and a read mark
E3: Untraced changes | changes in the pack that trace to no requirement | listed apart with the reason the agent gave; each has Request correction…
E4: Checks | tests, the documents check and the challenger's findings of the work item | each shows pass, fail or missing with a link to its output
E5: Review progress and Approve review… | count of nodes read and the reviewed tree hash | the button is disabled until every node is read and no correction is open; the hover names what is missing; it opens DLG-GATE-01
S1: state no pack: the review-packer has not run → 'No review pack' with Run review-packer (DLG-SESS-01)
S2: state changed: the tree differs from the reviewed hash → banner 'Changed since you read it: 3 files' with Review delta; Approve review… is disabled (UXR-REV-001)
S3: state approved: the review is approved and unmerged → 'Approved at tree 7c1e90a; merge next' with Start sdd-verify
I1: entry: Review in the view picker (⌘3), or the inbox row 'Review work item' (APP-7)
I2: Open diff on a node opens the diff viewer beside the map (SCR-REV-03); the knowledge pack opens as a pane (SCR-REV-02)
I3: Ask opens the comment popover (DLG-CMN-02); Request correction… opens DLG-REV-01
I4: ⌘↩ opens the approval sheet when enabled (DLG-GATE-01); Esc closes it
A1: A node is read as 'Requirement R-CAL-004, 2 files, 5 symbols, read'; read state is text as well as a mark
