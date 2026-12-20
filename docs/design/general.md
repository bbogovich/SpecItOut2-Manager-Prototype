# Rules for every app

The rules every screen of every app follows. A screen's own clauses add to them, never relax them.

### UXR-GEN-001 The apps are optional { #uxr-gen-001 }

The apps are optional.

| | Statement |
|---|---|
| C1 | Every action an app takes MUST be one the plugins' commands can take, so a project works without the apps; an app MUST NOT hold project state that the commands cannot read. |
| V1 | Delete the app's local data and run `sio issues list`; every project state is unchanged. |

### UXR-GEN-002 No process state in the apps { #uxr-gen-002 }

No process state in the apps.

| | Statement |
|---|---|
| C1 | The apps MUST keep only workspaces, layout, preferences and unfiled drafts; they MUST NOT keep a state machine of their own for items, issues or runs. |
| V1 | Inspect the app's support folder: it contains no item state; two apps on one workspace agree after a refresh. |

### UXR-GEN-003 Agents never approve { #uxr-gen-003 }

Agents never approve.

| | Statement |
|---|---|
| C1 | Gate controls (Approve, Request changes, Reject, Waive) MUST exist only in sheets a person opens; no app MUST send them to an agent session, and an agent's command MUST NOT be able to set `approved`. |
| C2 | An agent session's terminal or transcript MUST NOT render a control that decides a gate. |
| V1 | Attempt `sio issues label <n> --set approved --actor agent:implementer`; it is refused and the app shows the refusal. |
| V2 | Search every dock and transcript view for gate buttons; there are none. |

### UXR-GEN-004 Status is derived { #uxr-gen-004 }

Status is derived.

| | Statement |
|---|---|
| C1 | Every status an app shows MUST be derived from labels, queue entries and repository state, and MUST be read-only; no control MAY set a status by dragging or editing a field. |
| V1 | Compare each status shown with the plugin command that reports it; they agree. |

### UXR-GEN-005 Gates show evidence and consequences { #uxr-gen-005 }

Gates show evidence and consequences.

| | Statement |
|---|---|
| C1 | Before a person can decide a gate, the sheet MUST show the evidence and state what the decision changes; the Approve control MUST be unavailable, with its missing evidence named, when evidence is absent. |
| V1 | Open a gate on an item without its report: Approve is not offered and the sheet names the missing report. |

### UXR-GEN-006 The acting role is recorded { #uxr-gen-006 }

The acting role is recorded.

| | Statement |
|---|---|
| C1 | Every decision MUST record the person's handle and the role they acted in; a person MUST be able to act only in a role they hold; decisions MUST NOT be undone, only reversed by a new decision. |
| V1 | Decide an item as each role; the record names the role. Try a role not held; it is not offered. |

### UXR-GEN-007 Changes to approved items are change requests { #uxr-gen-007 }

Changes to approved items are change requests.

| | Statement |
|---|---|
| C1 | Editing an approved item MUST open a change request that names what it supersedes and shows a diff against the approved base; the approved text MUST remain unchanged until the request is approved. |
| V1 | Edit an approved feature from any view; a change request is filed and the feature text is unchanged. |

### UXR-GEN-008 IDs are chips { #uxr-gen-008 }

IDs are chips.

| | Statement |
|---|---|
| C1 | Every ID in any text MUST be shown as a chip that opens its item on click and its trace on ⌘-click, and offers Copy ID and Copy citation on right-click. |
| C2 | A chip MUST show its layer by colour and by a text prefix, and MUST be readable as one element by VoiceOver. |
| V1 | Click any ID in a page, a comment and a log; each opens an item. |

### UXR-GEN-009 One primary action per screen { #uxr-gen-009 }

One primary action per screen.

| | Statement |
|---|---|
| C1 | Each screen or sheet MUST have at most one borderedProminent control, and it MUST be the decision or the next step the screen exists for. |
| V1 | Review every screen mockup: at most one prominent control. |

### UXR-GEN-010 Sittings open where they ended { #uxr-gen-010 }

Sittings open where they ended.

| | Statement |
|---|---|
| C1 | Opening a workspace MUST restore each window's context, view, selection and scroll position, and MUST show the last re-entry note once. |
| V1 | Quit in the middle of a gate review, relaunch; the same item is selected and the note shows. |

### UXR-GEN-011 Agent work is visible { #uxr-gen-011 }

Agent work is visible.

| | Statement |
|---|---|
| C1 | Every running agent session MUST be listed in the sidebar of every app with a state dot; a session waiting on a person MUST be signalled in the sidebar, the inbox and a notification; item state MUST change only when the agent's own commands change it. |
| V1 | Start a session in one app; it appears in the other apps within five seconds. A question flashes the dot. |

### UXR-GEN-012 Failures name the command { #uxr-gen-012 }

Failures name the command.

| | Statement |
|---|---|
| C1 | Every failure MUST name the command that failed, show its output on request and offer Retry, Show log and, for setup problems, Fix setup; failures MUST NOT appear as an anonymous alert. |
| V1 | Force a failing `sio` call; the banner names it with Retry and Show log. |

### UXR-GEN-013 Readable by every role { #uxr-gen-013 }

Readable by every role.

| | Statement |
|---|---|
| C1 | Information MUST be readable by every role; actions a role cannot take MUST be hidden, not disabled, unless the reason helps the person (then the control stays and says why). |
| V1 | Switch roles; read-only information remains and controls vary. |

### UXR-GEN-014 No secrets in repositories { #uxr-gen-014 }

No secrets in repositories.

| | Statement |
|---|---|
| C1 | Tokens MUST be kept in the Keychain and referenced as `keychain:<alias>`; the apps MUST write only aliases, never names or e-mail addresses, into repositories. |
| V1 | Search a project's repositories after a session for tokens and e-mail addresses; none is found. |

### UXR-GEN-015 A requirement shows what it implements, both directions { #uxr-gen-015 }

A requirement shows what it implements, both directions.

| | Statement |
|---|---|
| C1 | Each requirement, use case and screen MUST show the items it traces to and the items that trace to it, and MUST warn when a criterion has no covering item. |
| V1 | Open a requirement; both lists are present; remove a covering test, a warning appears. |

### UXR-GEN-016 A diff is one step away { #uxr-gen-016 }

A diff is one step away.

| | Statement |
|---|---|
| C1 | On every item that changed since it was approved or since the person last saw it, a diff MUST be one step away (⌘D), state its base, and be openable in an external diff tool. |
| V1 | Open a changed item; ⌘D shows the diff with its stated base. |

### UXR-GEN-017 Every app shows the same workspace, inbox and agents { #uxr-gen-017 }

Every app shows the same workspace, inbox and agents.

| | Statement |
|---|---|
| C1 | Every app of the suite MUST open on the same workspaces, show the same inbox count and rows, and list the same running agent sessions, within five seconds of any change in any app. |
| C2 | Every app MUST provide the shared parts: sidebar, inbox, Acting as, quick open, agent dock (APP-6). |
| V1 | Decide a gate in SpecItOut; the inbox of BuildItOut drops the row within five seconds. |
| V2 | Start an agent in BuildItOut; the Agents section of SpecItOut lists it. |

### UXR-GEN-018 Accessibility baseline { #uxr-gen-018 }

Accessibility baseline.

| | Statement |
|---|---|
| C1 | Every chip, pill and state dot MUST have a VoiceOver label with its kind, value and state (for example "Approve, feature F-12, waiting two days"). |
| C2 | Every gate MUST be decidable from the keyboard alone. |
| C3 | Colour MUST NOT be the only signal of any state; each state MUST also differ by text or shape. |
| C4 | Text and controls MUST meet WCAG 2.2 AA contrast (4.5:1 text, 3:1 large text and controls) in light and dark appearance, MUST scale with system text size, and MUST honour Reduce Motion. |
| C5 | A terminal or transcript tab MUST be readable by VoiceOver line by line. |
| V1 | Walk each screen with VoiceOver; every chip reads in full. |
| V2 | Decide a gate with the keyboard only. |
| V3 | Run the contrast check on each mockup in both appearances. |
| V4 | Switch to the largest text size; nothing is cut off. |
