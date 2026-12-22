# Documentation sites and annotation

**App:** Shared kit · **Stage:** Throughout · **Personas:** 

## Use cases

### UC-DOC-01 Read a documentation site in the app { #uc-doc-01 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| All personas | — | — | [SCR-DOC-01](#scr-doc-01), [DLG-CMN-04](dialogs.md#dlg-cmn-04) | — |

**Serves.** [F-DOC-1](../definition/features/docs.md#f-doc-1-read-any-tiers-site-without-changing-the-repository) · **Satisfies.** F-DOC-1.AC1, F-DOC-1.AC2, F-DOC-1.AC3, F-DOC-1.AC4

**Goal.** Read any tier's documentation site of a project, at the current version or a version I pin, without changing the repository.

**Preconditions.**

1. A project with at least one tier that has a documentation site is in the workspace.

**Trigger.** The person opens Docs in the sidebar (⌘D), follows a doc link from an ID chip, or opens a tier's version from the sidebar.

**Main success scenario.**

1. The viewer shows the site of the last tier read, with a tier picker (definition, design, specification, implementation) and a version picker: Current, or a released version (SCR-DOC-01).
2. The first time, the app builds the site into its own folder with the project's docs client and shows progress; later, it reuses the build until the source changes.
3. The person reads, follows links and uses the site's search; links outside the site open in the system browser.
4. The person picks an earlier version; the site is built at that version from the tier's history and shown with a "Pinned: 0.3.1" banner.
5. The person edits a source file elsewhere; the page the person is reading refreshes within thirty seconds and keeps the scroll position.

**Alternatives and exceptions.**

- **2a** the build fails → the viewer shows the client's own error with Show log and Retry; the last good build stays readable (DLG-CMN-04).
- **2b** the site tool (MkDocs and its theme) is not installed → the viewer names the package and the project's `requirements.txt`, and offers to create the app's environment from it.
- **4a** the version does not exist → the picker lists only released versions; "Unreleased changes" is a separate entry for the current tree.

**Postconditions and record.** The built site is in the app's folder (`~/Library/Application Support/<app>/docs/<project>/<tier>/<version>/`); the repository is untouched.

**Gate.** None.

**Without the app.** `sio-docs build` or `vio-docs build` (current tree, writes `docs/` of the docs worktree; the app does this elsewhere); `sio-docs build --tier definition --at 0.3.1 --out <dir>`; `mkdocs serve -f mkdocs.yml`.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DOC-02 Annotate a passage { #uc-doc-02 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| All personas | — | — | [SCR-DOC-01](#scr-doc-01), [DLG-DOC-01](#dlg-doc-01), [SCR-DOC-02](#scr-doc-02) | — |

**Serves.** [F-DOC-2](../definition/features/docs.md#f-doc-2-annotate-a-passage) · **Satisfies.** F-DOC-2.AC1, F-DOC-2.AC2, F-DOC-2.AC3

**Goal.** Mark the passage I want to comment on and say what I think, precisely enough that it can be found again.

**Preconditions.**

1. A page is open in the viewer.

**Trigger.** The person turns on Annotate (⇧⌘A) in the viewer's toolbar.

**Main success scenario.**

1. Blocks of the page outline on hover (SCR-DOC-01).
2. The person clicks a block to mark it whole, or selects text inside a block; a small Annotate button appears at the selection.
3. The composer opens, showing the quote, the kind (comment, clarification, change request, page note, prompt), the target project and a body field (DLG-DOC-01).
4. The person writes the body and clicks Save; the mark is drawn on the page with an amber bar and listed in the side list (SCR-DOC-02).

**Alternatives and exceptions.**

- **2a** the passage is a diagram or an image → the block is marked and the quote says "diagram on line 42"; text selection is not offered.
- **2b** the passage is generated (a table of items, a navigation entry) → "This part is generated from <ID>"; the mark is made on the item's own source block.
- **4a** the person cancels → no mark is made.

**Postconditions and record.** The mark is stored locally (outside the repository) with quote, prefix, suffix, source file, source line, block hash and site version (ST-8: draft). Nothing is sent anywhere.

**Gate.** None.

**Without the app.** `sio notes add --page <page> --anchor-json '{"page":…,"heading-path":[…],"block":"…","quote":"…","spec-version":"0.3.1"}' --body "…"` files it directly; an unfiled mark has no equivalent.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DOC-03 File annotations as an issue or note { #uc-doc-03 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-PO | — | — | [SCR-DOC-02](#scr-doc-02), [DLG-DOC-01](#dlg-doc-01), [SCR-DOC-01](#scr-doc-01), [DLG-CMN-04](dialogs.md#dlg-cmn-04) | [FL-DOC-01](#fl-doc-01) |

**Serves.** [F-DOC-3](../definition/features/docs.md#f-doc-3-turn-annotations-into-issues-notes-and-agent-work) · **Satisfies.** F-DOC-3.AC1, F-DOC-3.AC2, F-DOC-3.AC3

**Goal.** Send my marks where they belong: an issue, a clarification question, a page note or an agent prompt.

**Preconditions.**

1. At least one mark exists, in draft.

**Trigger.** The person selects marks in the side list and clicks File… (⌘↩), or changes a mark's kind in the composer and clicks File.

**Main success scenario.**

1. The side list shows marks grouped by page and kind, with checkboxes (SCR-DOC-02).
2. The person selects one or more marks; the composer for several shows the combined quotes, one title and one body (DLG-DOC-01).
3. The person chooses what to make: Change request or Correction (an issue), Clarification (a `needs-clarification` question on the nearest issue or a new one), Page note, or Prompt for an agent.
4. The person chooses the target project (defaults to the tier's project) and clicks File.
5. The app runs the project's issue client with the anchor; the mark turns from draft to filed and shows the new ID chip (#58 or note n-3).
6. The page shows the filed mark with its chip; clicking the chip opens the item.

**Alternatives and exceptions.**

- **4a** a page note is chosen → the note is attached to the page and appears for the next reader; it cannot be edited (notes are write-once).
- **5a** the issue client fails (offline, locked) → the sheet stays open with the exact error and Retry; the marks stay in draft (DLG-CMN-04).
- **3a** Prompt for an agent → the marks and their instruction go to the Start agent sheet as the prompt (UC-SESS-01).
- **4b** the target project is a definition tier → the issue is typed as a change request that follows the tier's labels (`triage`); a specification tier gets a correction.

**Postconditions and record.** Each filed mark records its issue or note ID; the issue carries `--anchor-json` with page, heading path, block, quote and site version, so the issue shows the passage.

**Gate.** Filing is a proposal. The issue still goes through the tier's own gates.

**Without the app.** `sio issues create --type change-request --title "…" --body-file b.md --anchor-json '{…}'`; `sio notes add --page <page> --anchor-json '{…}' --body "…"`; `sio issues create --type clarification …`.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DOC-04 Ask an agent to draft the change and review the draft { #uc-doc-04 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-PO | document-author agent | — | [SCR-DOC-02](#scr-doc-02), [SCR-DOC-03](#scr-doc-03), [DLG-SESS-01](sessions.md#dlg-sess-01), [SCR-SESS-01](sessions.md#scr-sess-01) | [FL-DOC-01](#fl-doc-01) |

**Serves.** [F-DOC-3](../definition/features/docs.md#f-doc-3-turn-annotations-into-issues-notes-and-agent-work) · **Satisfies.** F-DOC-3.AC4, F-DOC-3.AC5

**Goal.** Have an agent draft the change my marks ask for, read the draft against the page, and decide.

**Preconditions.**

1. Marks of kind change request exist on pages of a project that can run an agent session.

**Trigger.** The person selects marks and chooses Ask agent to draft….

**Main success scenario.**

1. The app writes a request file listing each mark's page, source lines, quote and comment, and the instruction to write full revised pages into a draft folder and a status file (outside the repository).
2. The Start agent sheet opens with the request as its prompt (DLG-SESS-01); the person starts; the session reads the request file.
3. The Draft review view opens beside the dock, with status "Agent is drafting" and the session's dot (SCR-DOC-03).
4. The agent may ask a question in the terminal; the dot turns amber; the person answers in the terminal (UC-SESS-03).
5. The agent writes the draft and sets the status to drafted; the view shows the draft against the current page: unified or side-by-side diff with each changed block (SCR-DOC-03).
6. The person reads each change and clicks Accept, Revise… or Discard.
7. Accept files the change as an issue of the project, with the diff attached, the marks' anchors, and `--link` to the marks' originals; the marks turn filed.

**Alternatives and exceptions.**

- **6a** Revise… → a field for more instructions; the app writes the next request round; the draft is redone (round 2).
- **6b** Discard → the draft is deleted; the marks return to draft; nothing is filed.
- **5a** the status says failed → the view shows the agent's message with Retry and Show transcript.
- **5b** the page changed while the agent drafted → the view warns "Page changed since the draft started" and shows a three-way comparison; Accept is offered only after the person confirms.
- **7a** the issue client fails → Accept stays enabled; the draft is kept (DLG-CMN-04).

**Postconditions and record.** Accept creates an issue with the draft attached; no page is written. The request, draft and status are kept in the app's folder until discarded.

**Gate.** Only a person accepts. The agent's draft is never applied to the page by the app; the change enters the project's own change process.

**Without the app.** `sio-delegate run document-author --prompt-file request.md --background`, then `sio-delegate status <id>`; read `result.md`; `sio issues create --type change-request --body-file draft-summary.md --anchor-json '{…}'`.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DOC-05 See what changed since I last looked { #uc-doc-05 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| All personas | — | — | [SCR-DOC-01](#scr-doc-01) | — |

**Serves.** [F-DOC-4](../definition/features/docs.md#f-doc-4-annotations-follow-edits-see-what-changed) · **Satisfies.** F-DOC-4.AC4

**Goal.** See what changed in a site since I last looked at it.

**Preconditions.**

1. The person has read this site before (a last-look point exists) and the site has changed since.

**Trigger.** The person opens the site, or turns on Changes in the viewer's toolbar.

**Main success scenario.**

1. The page list shows a dot on every page changed since the last look and a count in the tier picker (SCR-DOC-01).
2. Within a page, changed blocks have a green bar and a tooltip "changed in 0.3.2: R-CAL-004".
3. The person clicks the version badge to open the comparison of the item with its previous version (SCR-DES-02 for design items).
4. The person clicks Mark all as read; the last-look point moves to the current version.

**Alternatives and exceptions.**

- **1a** first visit → no marks; "You are reading this site for the first time".
- **1b** a pinned older version is shown → changes are shown relative to that version's predecessor.

**Postconditions and record.** The last-look point (version and date) is stored locally per person, per site.

**Gate.** None.

**Without the app.** `sio-docs changes <from> <to> --each --why` (for a tier at two versions).

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DOC-06 Re-anchor or drop stale annotations { #uc-doc-06 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| All personas | — | — | [SCR-DOC-02](#scr-doc-02), [SCR-DOC-01](#scr-doc-01) | — |

**Serves.** [F-DOC-4](../definition/features/docs.md#f-doc-4-annotations-follow-edits-see-what-changed) · **Satisfies.** F-DOC-4.AC1, F-DOC-4.AC2, F-DOC-4.AC3

**Goal.** Keep my marks true after the document changes: re-anchor the ones that moved, deal with the rest.

**Preconditions.**

1. Marks exist on pages whose source changed.

**Trigger.** The app rebuilds a page and compares each mark with the new text; or the person opens the list and sees "3 need attention".

**Main success scenario.**

1. A mark whose block text is unchanged but moved keeps its place and is quietly updated (the person sees nothing).
2. A mark whose text changed slightly shows "text changed" on the list with the original quote and the nearest match (SCR-DOC-02).
3. The person chooses Re-anchor to the nearest match, Pick another passage, or Drop.
4. A mark whose text is gone shows "text gone" with the original quote; the person picks another passage or drops it.

**Alternatives and exceptions.**

- **1a** a filed mark (an issue) on a passage that changed → the issue is not edited; the list shows "issue #58 refers to a passage that has changed" with the comparison.
- **2a** two near matches → the list offers both with their context.

**Postconditions and record.** A re-anchored mark records the new anchor and keeps its original quote; a dropped mark is removed from the local store (a filed issue is never removed by this).

**Gate.** None.

**Without the app.** There is no command; `vio-docs locate "<quote>"` / `sio-docs locate "<quote>"` finds where a text now is.

**UX requirements.** _To link._ · **Sources.** _To cite._

## Flows

### FL-DOC-01 Annotation to issue or draft { #fl-doc-01 }

Use case [UC-DOC-03](#uc-doc-03), [UC-DOC-04](#uc-doc-04) · screens [SCR-DOC-02](#scr-doc-02), [DLG-DOC-01](#dlg-doc-01), [SCR-DOC-01](#scr-doc-01), [DLG-CMN-04](dialogs.md#dlg-cmn-04), [SCR-DOC-03](#scr-doc-03), [DLG-SESS-01](sessions.md#dlg-sess-01), [SCR-SESS-01](sessions.md#scr-sess-01)

**Flow chart.**

```mermaid
flowchart TD
  N1(["Annotate a passage"])
  N2["Choose the kind and target in the composer"]
  N3{"File directly or ask an agent to draft?"}
  N4["Run the issue or notes client with the anchor"]
  N5(["Issue or note filed; annotation shows its chip"]):::done
  N6["Agent drafts pages from the request file"]:::agent
  N7["Compare draft with the current page"]
  N8{"Accept, revise or discard?"}
  N9["File the change as an issue with the diff"]
  N10(["Draft deleted; annotations back to draft"]):::done
  N1 --> N2
  N2 --> N3
  N3 -- "file" --> N4
  N3 -- "draft" --> N6
  N4 --> N5
  N6 --> N7
  N7 --> N8
  N8 -- "accept" --> N9
  N8 -- "revise" --> N6
  N8 -- "discard" --> N10
  N9 --> N5
  classDef gate fill:#1d1d1f,color:#fff,stroke:#1d1d1f
  classDef agent fill:#fff3d6,stroke:#f0c46b,color:#7a4b00
  classDef done fill:#ddf3e4,stroke:#1a7f37,color:#1a7f37
```

**Sequence.** _To draw, if the task crosses the app boundary._

**Notes.** From a marked passage to an issue, or to a draft the person reads first.

## Screens and dialogs

### DLG-DOC-01 Annotation composer { #dlg-doc-01 }

**Kind:** Sheet · **Use cases:** [UC-DOC-02](#uc-doc-02), [UC-DOC-03](#uc-doc-03), [UC-SPEC-03](specify.md#uc-spec-03) · **Status:** draft

**Purpose.** One sheet for every kind of annotation, with the quote on top so the person always sees what they are talking about.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Annotation composer", id: "DLG-DOC-01", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  Text("Annotate passage").font(.title3).bold()
  VStack(alignment: .leading, spacing: 2) {
    Text("Specification 1.2.0 · call-times.md line 14").font(.caption).foregroundStyle(.secondary)
    Text("“Changing a call time notifies every member of the department within one minute.”").font(.callout).padding(8).background("#fff4e0").cornerRadius(6)
  }.id("E1").callout(1, alignment: .topTrailing)
  HStack { Text("Kind").frame(width: 90); Picker("Kind", selection: "Change request") { Text("Comment"); Text("Clarification"); Text("Change request"); Text("Page note"); Text("Prompt for an agent") }.labelsHidden() }.id("E2").callout(2, alignment: .topTrailing)
  HStack { Text("Project").frame(width: 90); Picker("Project", selection: "CallSheet-Spec") { Text("CallSheet-Spec"); Text("CallSheet Definition") }.labelsHidden() }.id("E3").callout(3, alignment: .topTrailing)
  VStack(alignment: .leading, spacing: 2) { Text("Comment"); TextEditor(text: "Late calls need a 30-minute grace window before members are notified.").frame(height: 80) }.id("E4").callout(4, alignment: .topTrailing)
  HStack { Button("Delete").foregroundStyle("#e03131"); Spacer(); Button("Cancel"); Button("Save draft"); Button("File…").buttonStyle(.borderedProminent).id("E5").callout(5, alignment: .top) }
}
.padding(16).frame(width: 560)
```

**States.**

- state saving: the client is running → buttons disabled with a spinner
- state failed: the client reported an error → its words with Retry and Show log; the annotation stays a draft (DLG-CMN-04)

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Anchor quote | the marked text with its page, source file and line, and the site version | read-only; shows "block" or "selection"; the quote is kept with the annotation whatever happens to the page |
| Kind | comment, clarification, change request, page note, prompt for an agent | comment stays local; the others file when the person clicks File… |
| Target project | the projects the tier's issues go to | defaults to the tier's project; a prompt kind shows the agent skill instead |
| Body | the person's text | required for every kind; keeps a draft if the sheet is cancelled |
| File… | kind, target, body and anchor | runs the project's issue or notes client with `--anchor-json`; the chip of the result replaces the button |

</div>

**Entry and exit.**

- entry: after marking a passage (UC-DOC-02); Edit on an annotation row
- ⌘↩ files; Esc keeps the draft and closes

### SCR-DOC-01 Documentation site viewer { #scr-doc-01 }

**Kind:** View · **Use cases:** [UC-DOC-01](#uc-doc-01), [UC-DOC-02](#uc-doc-02), [UC-DOC-03](#uc-doc-03), [UC-DOC-05](#uc-doc-05), [UC-DOC-06](#uc-doc-06), [UC-SPEC-10](specify.md#uc-spec-10), [UC-SPEC-11](specify.md#uc-spec-11), [UC-DEL-04](deliver.md#uc-del-04), [UC-VIBE-06](vibe.md#uc-vibe-06) · **Status:** draft

**Purpose.** The reading view for any tier's site, built outside the repository, with annotation and the changes since the last look.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Documentation site viewer — SpecItOut", id: "SCR-DOC-01", device: .desktop, chrome: "macos")

SIOWindow(app: "SpecItOut", views: ["Define", "Specify", "Release", "Trace"], view: "Specify", role: "Spec Maintainer", selection: "Docs") content: {
  VStack(alignment: .leading, spacing: 0) {
    HStack(spacing: 8) {
      Picker("Tier", selection: "Specification") { Text("Definition"); Text("Design"); Text("Specification"); Text("Implementation") }.pickerStyle(.segmented)
      Picker("Version", selection: "Current") { Text("Current"); Text("1.2.0"); Text("1.1.0") }
      Spacer()
      Toggle("Changes since 1.1.0", isOn: true)
      Toggle("Annotate", isOn: true)
    }
    .padding(8).id("E1").callout(1, alignment: .topTrailing)
    Divider()
    HStack(alignment: .top, spacing: 0) {
      VStack(alignment: .leading, spacing: 4) {
        Text("Pages").font(.caption).foregroundStyle(.secondary)
        Label("Overview", systemImage: "doc.text")
        HStack { Label("Call times", systemImage: "doc.text"); Circle().fill("#2f9e44").frame(width: 7, height: 7) }
        Label("Departments", systemImage: "doc.text")
        Label("Export", systemImage: "doc.text")
      }
      .padding(8).frame(width: 150).id("E2").callout(2, alignment: .topTrailing)
      VStack(alignment: .leading, spacing: 8) {
        Text("Call times").font(.title2)
        Text("A call time is the hour a department must be on set. It is entered per department and per shooting day.").padding(6).background("#e6fcf5").id("E3").callout(3, alignment: .topTrailing)
        Text("Changing a call time notifies every member of the department within one minute.").padding(6).background("#fff4e0").border("#f08c00").id("E4").callout(4, alignment: .topTrailing)
        Text("The grid shows one row per department.")
      }
      .padding(12).frame(maxWidth: .infinity)
      VStack(alignment: .leading, spacing: 6) {
        Text("Annotations (3)").font(.headline)
        Row("Notify within one minute — how?", subtitle: "clarification · draft")
        Row("Add late-call rule", subtitle: "change request · draft").selected()
        Row("Typo in grid text", subtitle: "stale · text changed")
        Button("File…", systemImage: "paperplane").buttonStyle(.borderedProminent)
      }
      .padding(8).frame(width: 240).id("E5").callout(5, alignment: .topTrailing)
    }
    .frame(maxHeight: .infinity)
  }
} inspector: {
  EmptyView()
} terminal: {
  AgentDock(tabs: ["Spec author · F-14"], lines: ["⏺ Waiting for a request from the viewer"])
}
```

**States.**

- state building: the first build → progress with the client's command
- state failed: the build failed → the client's error with Show log and Retry; the last good build remains (DLG-CMN-04)
- state pinned: an older version → banner "Pinned: 1.1.0 — read-only" and annotation is off
- state no site: the project has no documentation tier → "This project has no documentation" with the tiers it could have
- state stale annotations: marks needing attention → the list header shows "1 needs attention" (UC-DOC-06)

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Toolbar | the project's tiers and versions | tier picker; version picker (Current, released versions, Unreleased); Changes toggle shows what changed since the last look; Annotate toggle arms annotation (⇧⌘A) |
| Page list | the site's navigation | a dot on pages changed since the last look; an amber mark on pages with annotations |
| Page | the built site in a web view | links inside the site stay; links outside open in the system browser; changed blocks show a green bar |
| Annotated block | the person's annotations | amber bar and tint; a selected annotation scrolls to its block |
| Annotation list | the annotations on this page | each row shows kind, first words and state (draft, filed, stale); File… sends the selected ones (UC-DOC-03) |

</div>

**Entry and exit.**

- entry: Docs in the sidebar (⌘D); a doc link from an ID chip; Open site from a project row
- Annotate on: blocks outline on hover; click marks a block; selecting text and choosing Annotate marks the selection (UC-DOC-02)
- Clicking an annotation in the list scrolls the page to it; clicking a filed chip opens the issue
- ⌘F finds in the page; ⌘[ and ⌘] go back and forward

### SCR-DOC-02 Annotation list { #scr-doc-02 }

**Kind:** Pane · **Use cases:** [UC-DOC-02](#uc-doc-02), [UC-DOC-03](#uc-doc-03), [UC-DOC-04](#uc-doc-04), [UC-DOC-06](#uc-doc-06) · **Status:** stub

**Purpose.** The list of annotations. Stub: the viewer's side list shows the same rows for one page.

**Mockup.** _To draw._

**States.**

- state empty: no annotations → "Turn on Annotate to mark a passage"

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Annotation list | annotations of the site, grouped by page and kind | rows with kind, quote, state; multi-select; File… and Ask agent to draft…; stale ones listed first |

</div>

**Entry and exit.**

- entry: the side list of the viewer (SCR-DOC-01), or Annotations in the sidebar for all projects

### SCR-DOC-03 Draft review { #scr-doc-03 }

**Kind:** View · **Use cases:** [UC-DOC-04](#uc-doc-04), [UC-DEF-03](define.md#uc-def-03), [UC-SPEC-02](specify.md#uc-spec-02) · **Status:** draft

**Purpose.** The reading of an agent's draft before it enters the project. The draft is never applied to the page; accepting it files the change for the project's own process.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Draft review — SpecItOut", id: "SCR-DOC-03", device: .desktop, chrome: "macos")

SIOWindow(app: "SpecItOut", views: ["Define", "Specify", "Release", "Trace"], view: "Specify", role: "Spec Maintainer", selection: "Docs") content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack { Text("Draft for 2 annotations · round 1").font(.title3); Pill(text: "drafted", tint: "#1c7ed6"); Spacer(); Text("call-times.md").font(.callout).monospaced() }
    Text("Summary: adds a 30-minute grace window; changes one paragraph and adds one.").font(.callout).foregroundStyle(.secondary).id("E1").callout(1, alignment: .topTrailing)
    HStack(alignment: .top, spacing: 12) {
      VStack(alignment: .leading, spacing: 4) {
        Text("Current page").font(.caption).foregroundStyle(.secondary)
        Text("  Changing a call time notifies every member of the department within one minute.").font(.callout).monospaced().padding(4).background("#ffe3e3")
        Text("  The grid shows one row per department.").font(.callout).monospaced()
      }
      .frame(maxWidth: .infinity)
      VStack(alignment: .leading, spacing: 4) {
        Text("Draft").font(.caption).foregroundStyle(.secondary)
        Text("+ Changing a call time notifies every member of the department within one minute, unless the change is within 30 minutes of the call.").font(.callout).monospaced().padding(4).background("#d3f9d8")
        Text("+ A late call keeps its grace window for 30 minutes.").font(.callout).monospaced().padding(4).background("#d3f9d8")
        Text("  The grid shows one row per department.").font(.callout).monospaced()
      }
      .frame(maxWidth: .infinity)
    }
    .padding(8).border(.separator).id("E2").callout(2, alignment: .topTrailing)
    HStack { Button("Discard").foregroundStyle("#e03131"); Button("Revise…"); Spacer(); Button("Accept — file as issue").buttonStyle(.borderedProminent) }.id("E3").callout(3, alignment: .topTrailing)
    Text("Accept files a change request with this diff. No page is edited.").font(.caption).foregroundStyle(.secondary).id("E4").callout(4, alignment: .topTrailing)
  }
  .padding(12)
} inspector: {
  EmptyView()
} terminal: {
  AgentDock(tabs: ["Spec author · F-14"], lines: ["⏺ Wrote draft/call-times.md", "⏺ status.json: drafted"])
}
```

**States.**

- state drafting: the agent has not finished → "Agent is drafting", dot and Stop; the comparison is empty
- state drafted: status is drafted → comparison and actions enabled
- state failed: status is failed → the agent's message with Retry and Show transcript
- state page changed: the page changed since the draft began → three-way comparison; Accept asks to confirm
- state waiting: the agent asked a question → "Waiting for you in the terminal" and the dock opens (UC-SESS-03)

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Draft summary | the agent's `status.json` summary and the annotations it answers | read-only; round number; the dot of the session that drafts |
| Comparison | the current page and the agent's draft, line by line | red for removed, green for added; each changed block can be collapsed; a banner appears if the page changed since the draft began |
| Actions | the draft | Accept files it as an issue (UC-DOC-04); Revise… asks for more with another round; Discard deletes the draft |
| Note | what Accept does | "Accept files a change request with this diff. No page is edited." |

</div>

**Entry and exit.**

- entry: after Ask agent to draft… (UC-DOC-04); a draft in the Inbox
- ⌘↩ accepts the draft; Esc closes the view and keeps the draft

## UX requirements

### UXR-DOC-001 Viewing or annotating never writes into the repository { #uxr-doc-001 }

The earlier viewer kept the repository clean by building elsewhere. That is now a rule.

| | Statement |
|---|---|
| C1 | Building a site for reading MUST write only into the app's own folder, using an overlay configuration that inherits the project's. |
| C2 | Viewing or annotating MUST NOT create, change or delete any file, branch or tag in the project repository. |
| C3 | The overlay MUST stamp each block with its source line and the page's source path, and MUST NOT replace the project's own extensions or hooks. |
| C4 | An unfiled annotation MUST be stored outside the repository. |
| V1 | `git status --porcelain` and `git branch` of the project are unchanged after a reading and annotating session. |
| V2 | The rendered HTML of a page with and without the overlay is identical except for the stamps. |

### UXR-DOC-002 An annotation keeps its anchor quote and flags itself stale { #uxr-doc-002 }

The old viewer stored a hash and never compared it. Comparison is what makes an annotation trustworthy.

| | Statement |
|---|---|
| C1 | An annotation MUST keep its anchor quote, prefix, suffix, source path, source line, block hash and the site version. |
| C2 | When a page changes, every annotation MUST be compared with it: same place, moved, changed, or gone. |
| C3 | An annotation whose text no longer matches MUST be flagged stale and show its original quote; it MUST NOT silently point at another passage. |
| C4 | A filed issue MUST carry the anchor, and MUST NOT be edited when the passage changes. |
| V1 | Edit a marked paragraph; the annotation shows "text changed" with its original quote. |
| V2 | Move a marked paragraph to another place; the annotation follows and is not flagged. |
