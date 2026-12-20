---
id: UC-NAV-01
title: Choose the acting role
status: active
version: 0.1.0
rev: 0
maturity: draft
area: NAV
persona: [all]
serves: [F-NAV-1]
realizes: [F-NAV-1.UC-3]
satisfies: [F-NAV-1.AC6, F-GEN-1.AC2]
screens: [DLG-SHELL-02, SCR-SHELL-01]
source: [SRC-2#UC-NAV-01]
hash: 938aa5cd82b8
pins: [definition@0.2.0]
---

G1: Focus the window on one role: the default view, the inbox, the panes and the decision controls follow it.
P1: The person holds roles in the project of the current context (from the project's roles); a person with one role has nothing to choose.
T1: The person clicks "Acting as" in the toolbar, or chooses Go ▸ Acting as (⌥⌘R).
S1: The Acting as menu lists the roles the person holds in this project, the current one checked, and the number of decisions waiting on each (DLG-SHELL-02).
S2: The person chooses a role.
S3: The window switches to that role's default place (APP-8); the inbox lists only what waits on that role; controls for other roles' decisions disappear (SCR-SHELL-01).
S4: The person chooses "All my roles" to list the decisions of every role they hold, each row naming its role.
X1: S1 — the person holds one role → the toolbar shows the role as plain text and there is no menu.
X2: S1 — the project's roles cannot be read → the menu shows the last known roles with a banner naming the failed command (DLG-CMN-04).
O1: The role is held by this window until changed, remembered for the project, and recorded on every decision taken in it (`--actor human:<alias>`, role in the record).
K1: A person can act only in a role they hold; the menu offers no other (UXR-GEN-006).
W1: Roles are read from the project's `.specitout/sdd.json`; the plugins have no role switch, so a decision names its role in the comment the app writes (UXQ-1).
