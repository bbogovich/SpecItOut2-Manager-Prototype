# Journeys

One journey per persona: the sittings, the apps and the use cases, in order, with the hand-offs between
people and agents and the touchpoint budget. Each journey has a tutorial in the user guide.

### JR-ADM Workspace owner: a machine ready for the suite { #jr-adm }

**Persona:** PER-ADM



| Step | Sitting, use cases, time |
|---|---|
| SpecItOut's first launch runs the setup checklist and fixes what is missing (UC-SET-01). |
| The owner creates a workspace and adds existing projects, fixing a project whose plugin is not enabled (UC-SET-02, UC-SET-03, UC-SET-09). |
| The owner connects the forge with a token in the Keychain and sets models and agent hosts (UC-SET-05, UC-SET-06, UC-SET-07). |
| The owner initializes a new product with its tiers after reading the dry run (UC-INIT-01). |

**Hand-offs.** _None._

**Touchpoint budget.**

- From a fresh machine to an initialized product in one sitting, with nothing written before the dry run is confirmed.

### JR-ARC Architect: verdicts, reviews and a specification made ready { #jr-arc }

**Persona:** PER-ARC



| Step | Sitting, use cases, time |
|---|---|
| ArchItOut's queue lists a design awaiting a verdict; the architect records feasibility and allocation (UC-ARC-01, UC-ARC-04). |
| A feature flagged for architect review opens with its impact summary and integrity checks (UC-ARC-06, UC-ARC-07). |
| The architect approves the specification change set the Spec Maintainer prepared (UC-SPEC-04). |
| The architect declares the specification ready; implementation issues can be cut (UC-ARC-10). |

**Hand-offs.**

- To BuildItOut — the developer's queue fills.

**Touchpoint budget.**

- A verdict takes one sheet; an architect review shows every affected requirement on one screen.

### JR-DEV Developer: a work item from batch to sign-off { #jr-dev }

**Persona:** PER-DEV



| Step | Sitting, use cases, time |
|---|---|
| BuildItOut opens on the Queue; the developer accepts the batch decomposition cut from the specification (UC-IMPL-02). |
| The developer starts the queue; an implementer session per issue runs in the dock (UC-IMPL-03). |
| An agent waits for a question; the dot flashes amber in every app and the developer answers (UC-IMPL-04, UC-SESS-03). |
| The work item's issues reach in-review; the developer reviews the change map by requirement and approves (UC-REV-01, UC-REV-06). |
| A failed verification item comes back as a bug; the developer triages and diagnoses it (UC-COR-01, UC-COR-02). |
| Verified issues are signed off and closed. |

**Hand-offs.** _None._

**Touchpoint budget.**

- One issue per clean agent session; no question waits more than one hour unseen during working hours.

### JR-PO Product Owner: from an idea to an accepted release { #jr-po }

**Persona:** PER-PO



| Step | Sitting, use cases, time |
|---|---|
| SpecItOut opens on the Inbox; Ana, acting as Product Owner, files a feature from a brief and a definition-author agent drafts it in the dock (UC-DEF-01). |
| Ana answers the clarification markers the reviewer left, then approves the feature in the gate sheet (UC-DEF-15, UC-DEF-03, UC-DEF-04). |
| The approved feature is applied and handed off; design issues appear in MockItOut's inbox (UC-DEF-04). |
| Ana approves the design and watches the feature move to Specifying on the board (UC-DEF-13). |
| Ana runs the acceptance items and accepts the work item (UC-DEL-08, UC-DEL-09). |
| Ana prepares the release, reads the readiness report and records go (UC-DEL-06, UC-DEL-01, UC-DEL-02, UC-DEL-03). |

**Hand-offs.**

- To MockItOut — the designer designs; the design's approval returns to Ana's inbox in SpecItOut (UC-DES-09).
- To ArchItOut and BuildItOut — the architect makes the specification ready; developers implement and testers verify.

**Touchpoint budget.**

- Two decisions a day reach Ana's inbox per active feature at most; each takes one sheet, under five minutes with the evidence open.

### JR-PROTO Prototyper: from a description to a graduated prototype { #jr-proto }

**Persona:** PER-PROTO



| Step | Sitting, use cases, time |
|---|---|
| From SpecItOut, the prototyper starts a new prototype from a paragraph; VibeItOut opens on it (UC-INIT-08, UC-VIBE-01). |
| In the Prompt view, the prototyper asks for a feature; vibe-change defines, designs, specifies and queues it (UC-VIBE-02). |
| Play runs the queue, one fresh agent per issue; the as-built site shows what changed (UC-VIBE-04, UC-VIBE-06). |
| A parked question is answered and the issue re-queued (UC-VIBE-05). |
| Prompt about this on a screen of the site asks for a change in place (UC-VIBE-07). |
| Health and an audit say the prototype is ready; graduation creates SpecItOut repositories and freezes the prototype (UC-VIBE-08, UC-VIBE-10). |

**Hand-offs.**

- To SpecItOut and BuildItOut — the product continues under the full lifecycle.

**Touchpoint budget.**

- Nothing in VibeItOut asks for an approval; a prompt to running code needs no other app.

### JR-QA QA tester: verification items with evidence { #jr-qa }

**Persona:** PER-QA



| Step | Sitting, use cases, time |
|---|---|
| BuildItOut opens on Verify, listing the verification items ready to run (UC-TEST-01). |
| The tester runs an item step by step, attaching evidence, and passes or fails it (UC-TEST-02). |
| A failure becomes a bug that inherits the item's trace (UC-TEST-03). |

**Hand-offs.**

- To the developer — the bug is triaged and diagnosed in BuildItOut.

**Touchpoint budget.**

- Filing a bug from a failed item takes one sheet with the trace pre-filled.

### JR-SM Spec Maintainer: requirements arrive, a change set leaves { #jr-sm }

**Persona:** PER-SM



| Step | Sitting, use cases, time |
|---|---|
| SpecItOut opens on Specify; a batch of pushed requirements waits in the incoming list (UC-SPEC-01). |
| A spec-author agent drafts the requirements; the maintainer refines them in the document with annotations (UC-SPEC-02, UC-DOC-02). |
| An unclear passage becomes a clarification on the work item (UC-DOC-03). |
| The change set is marked ready and the architect approves it (UC-SPEC-04). |
| The change is applied with a new specification version; suspects downstream are listed (UC-SPEC-04, UC-TRC-04). |

**Hand-offs.** _None._

**Touchpoint budget.**

- Every requirement in the change set is reviewed as a diff against its base.

### JR-SOLO Solo developer: every role in one day { #jr-solo }

**Persona:** PER-SOLO



| Step | Sitting, use cases, time |
|---|---|
| SpecItOut opens with the re-entry note from yesterday's sitting and the inbox across all roles (UC-NAV-05, UC-NAV-02). |
| Acting as Product Owner, the developer approves a feature; acting as Architect, approves its change set (UC-GATE-01). |
| Back in SpecItOut, an annotation on the specification becomes a clarification (UC-DOC-02). |
| A prototype's run in VibeItOut parked a question; the developer answers it from the inbox (UC-VIBE-05). |
| End sitting: a re-entry note is drafted and the findings captured to the vault (UC-NAV-05, UC-KNW-05). |

**Hand-offs.**

- Open in BuildItOut from the inbox — the queue runs; the agent dock in SpecItOut still shows its sessions.

**Touchpoint budget.**

- Switching roles never needs another window; every decision is one inbox row away.

### JR-UX UX designer: a feature designed and approved { #jr-ux }

**Persona:** PER-UX



| Step | Sitting, use cases, time |
|---|---|
| MockItOut's inbox shows the design issue filed by the hand-off for F-12 (UC-DES-01). |
| The designer opens the feature design workspace and drafts screens with mockitdown, prompting an agent for a first canvas (UC-DES-03, UC-DES-06). |
| The UX reviewer agent's report comes back; the designer revises and compares against the current design (UC-DES-10, UC-DES-04, UC-DES-05). |
| A later change request marks two screens suspect; the designer revises them (UC-DES-07). |

**Hand-offs.**

- To ArchItOut for a verdict, then to SpecItOut, where the Product Owner approves the design (UC-DES-09).

**Touchpoint budget.**

- A screen revision is one draft and one compare; no file leaves the design repository.
