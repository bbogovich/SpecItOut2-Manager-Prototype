---
id: UC-DOC-05
title: See what changed since I last looked
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DOC
persona: [all]
serves: [F-DOC-4]
realizes: [F-DOC-4.UC-2]
satisfies: [F-DOC-4.AC4]
screens: [SCR-DOC-01]
source: [SRC-2#UC-NAV-07, SRC-10#drift]
hash: ea34dfd8e2bf
pins: [definition@0.2.0]
---

G1: See what changed in a site since I last looked at it.
P1: The person has read this site before (a last-look point exists) and the site has changed since.
T1: The person opens the site, or turns on Changes in the viewer's toolbar.
S1: The page list shows a dot on every page changed since the last look and a count in the tier picker (SCR-DOC-01).
S2: Within a page, changed blocks have a green bar and a tooltip "changed in 0.3.2: R-CAL-004".
S3: The person clicks the version badge to open the comparison of the item with its previous version (SCR-DES-02 for design items).
S4: The person clicks Mark all as read; the last-look point moves to the current version.
X1: S1 — first visit → no marks; "You are reading this site for the first time".
X2: S1 — a pinned older version is shown → changes are shown relative to that version's predecessor.
O1: The last-look point (version and date) is stored locally per person, per site.
K1: None.
W1: `sio-docs changes <from> <to> --each --why` (for a tier at two versions).
