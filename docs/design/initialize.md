# Initialize projects

**App:** SpecItOut · **Stage:** Initialize · **Personas:** 

## Use cases

### UC-INIT-01 Initialize a new product { #uc-init-01 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-SOLO | project-initializer agent | — | [SCR-INIT-01](#scr-init-01), [DLG-GATE-01](dialogs.md#dlg-gate-01) | [FL-INIT-01](#fl-init-01) |

**Serves.** [F-INIT-1](../definition/features/initialize.md#f-init-1-initialize-a-product-and-its-tiers) · **Satisfies.** F-INIT-1.AC1, F-INIT-1.AC2, F-INIT-1.AC3, F-INIT-1.AC5, F-INIT-1.AC6

**Goal.** Answer the initialization questions and place the product's definition, design, specification and implementation in the layout that fits, then start working.

**Preconditions.**

1. The prerequisites are ok; a folder exists where the product's repositories go.

**Trigger.** The person chooses File > New Product… or Initialize in the Workspace manager (SCR-INIT-01).

**Main success scenario.**

1. Step 1, Product and layout: the person types the product name and the target folder and chooses federated, consolidated or standalone; the sheet explains each in one line and shows the repositories it would make (SCR-INIT-01).
2. Step 2: for a product with an implementation, the person gives its kind, language, platform and template (UC-INIT-02); otherwise leaves it out (SCR-INIT-01).
3. Step 3: the person chooses the design tier: yes, no, or automatic; automatic creates it when the product has a user interface (SCR-INIT-01).
4. Step 4, Plan: the app runs the dry run and lists the files, branches, queues and manifests per repository, with warnings (SCR-INIT-01).
5. The person reviews the plan and confirms it (UC-INIT-03, DLG-GATE-01).
6. Progress shows each repository as it is created; the new projects appear in the workspace sidebar (SCR-INIT-01).
7. Forge step: the person chooses Create repositories on GitHub, Connect existing, or Stay local; creating shows owner, name and visibility per repository (SCR-INIT-01, UC-SET-05).
8. Done: the window offers Open definition, Open the implementation project, or Close (SCR-INIT-01).

**Alternatives and exceptions.**

- **1a** the target folder already holds a repository with `.specitout/sdd.json` → the step names it and offers Add to workspace instead (UC-SET-03).
- **4a** the dry run reports an error (a name is invalid, a branch exists) → the plan shows it in red and Confirm stays disabled; Back changes the answers.
- **6a** a step fails → the window lists what was created and what was not, with Retry from this step and Show log (DLG-CMN-04).
- **7a** no forge account → the step offers Add account (UC-SET-05) or Stay local; the choice can be changed later.

**Postconditions and record.** The repositories, branches, manifests and issue queues exist as planned; each new project is in the workspace with the plugin its kind requires; the confirmation is recorded.

**Gate.** Initialization is gated by the person's confirmation of the dry run (DLG-GATE-01); an agent runs the apply only after it.

**Without the app.** `sio init --name CallSheet --layout federated --dir ~/Projects/CallSheet --design auto` (dry run) then the same with `--apply`; the forge step is `sio issues forge --create github …`.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-INIT-02 Initialize an implementation project { #uc-init-02 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-DEV | project-initializer agent | — | [SCR-INIT-01](#scr-init-01) | [FL-INIT-01](#fl-init-01) |

**Serves.** [F-INIT-2](../definition/features/initialize.md#f-init-2-initialize-an-implementation-project-and-set-its-pins) · **Satisfies.** F-INIT-2.AC1, F-INIT-2.AC2

**Goal.** Describe an implementation project and start it from the template that fits.

**Preconditions.**

1. A specification project exists, or is being created with the product (UC-INIT-01).

**Trigger.** The person chooses File > New Implementation Project, or the second step of the product wizard (SCR-INIT-01).

**Main success scenario.**

1. The person chooses the kind (app, library, cli, service, other) and types the language, platforms, framework, targets and dependencies (SCR-INIT-01).
2. The Templates list shows each matching template with the reason it matches (kind, language, platform); the person selects one or None (SCR-INIT-01).
3. The summary lists the implementation profiles (impl-*) that will be added with the template (SCR-INIT-01).
4. The person continues to the plan and confirms it (UC-INIT-03).
5. The person chooses the specification and version the project pins to (UC-INIT-06) (SCR-INIT-01).

**Alternatives and exceptions.**

- **2a** no template matches → the list says so and offers Start without a template and Show all templates.
- **2b** the person changes the platform → the list refreshes and the previous choice stays selected if it still matches.
- **1a** the language has no profile → the summary notes that only the generic profile applies.

**Postconditions and record.** The implementation project exists with the chosen template and profiles, a pin to the specification, and an entry in the workspace.

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** `sio templates match --kind app --platform macos --language swift`, then `sio init --name CallSheet-macOS --layout standalone --dir … --impl-kind app --lang swift --platform macos --template <id>` (dry run) and `--apply`.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-INIT-03 Review and confirm the initialization dry run { #uc-init-03 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-DEV | project-initializer agent | — | [SCR-INIT-01](#scr-init-01), [DLG-GATE-01](dialogs.md#dlg-gate-01) | [FL-INIT-01](#fl-init-01) |

**Serves.** [F-INIT-1](../definition/features/initialize.md#f-init-1-initialize-a-product-and-its-tiers) · **Satisfies.** F-INIT-1.AC1, F-INIT-1.AC2, F-INIT-1.AC4

**Goal.** See every file, branch and queue that initialization would create and confirm it.

**Preconditions.**

1. The wizard has the answers it needs and the dry run has run (UC-INIT-01 or UC-INIT-02).

**Trigger.** The wizard reaches its Plan step (SCR-INIT-01).

**Main success scenario.**

1. The plan lists repositories as groups; each shows its folder, branches (main, docs, issues), files to create, manifests (`sdd.json`, `docs.json`) and the issue queue (SCR-INIT-01).
2. Warnings are listed first: existing folders, a non-empty folder, a name that conflicts (SCR-INIT-01).
3. The person opens a file in the plan to see its content as it will be written (SCR-INIT-01).
4. The person clicks Confirm and apply…; the gate sheet opens with the plan summary as its evidence (DLG-GATE-01).
5. The person decides Confirm; the apply starts (SCR-INIT-01).

**Alternatives and exceptions.**

- **1a** the person wants a different layout → Back returns to step 1; the plan is recomputed.
- **4a** the person clicks Cancel → nothing is written; the answers are kept for the next try.
- **2a** a warning is an error → Confirm stays disabled and the error says what to change.

**Postconditions and record.** The plan was decided by a person; the decision is recorded with `--actor human:<alias>` and the time; the apply creates exactly what was listed.

**Gate.** This is the Initialize gate: only a person confirms it (UXR-INIT-001, UXR-GEN-003).

**Without the app.** Run `sio init …` without `--apply`, read the plan, then run it again with `--apply`.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-INIT-04 Create a domain and register components { #uc-init-04 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-ARC | — | — | [SCR-INIT-02](#scr-init-02) | — |

**Serves.** [F-INIT-1](../definition/features/initialize.md#f-init-1-initialize-a-product-and-its-tiers) · **Satisfies.** F-INIT-1.AC7

**Goal.** Create the domain project with its codes, components, consumers and roles by alias.

**Preconditions.** _To write._

**Trigger.** The Architect chooses New Domain in the Workspace manager.

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-INIT-05 Add a component or product variant { #uc-init-05 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-ARC | — | — | [SCR-INIT-01](#scr-init-01), [SCR-INIT-02](#scr-init-02) | — |

**Serves.** [F-INIT-1](../definition/features/initialize.md#f-init-1-initialize-a-product-and-its-tiers) · **Satisfies.** F-INIT-1.AC7

**Goal.** Add a library, app or variant to an existing product and register it in the domain.

**Preconditions.** _To write._

**Trigger.** The Architect chooses Add component in the Domain registry.

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-INIT-06 Set or move a pin between tiers { #uc-init-06 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-DEV | — | — | [SCR-SET-04](setup.md#scr-set-04) | — |

**Serves.** [F-INIT-2](../definition/features/initialize.md#f-init-2-initialize-an-implementation-project-and-set-its-pins) · **Satisfies.** F-INIT-2.AC3, F-INIT-2.AC4, F-INIT-2.AC5

**Goal.** Pin an implementation to a specification version, or a specification to a definition version, and move the pin knowing its effect.

**Preconditions.**

1. The project has an upstream tier with at least one released version.

**Trigger.** The person opens Project settings and the Pins section, or clicks the pin badge in the sidebar (SCR-SET-04).

**Main success scenario.**

1. Pins lists each upstream tier with the pinned version and the latest released version (SCR-SET-04).
2. The person chooses a new version from the list (SCR-SET-04).
3. The sheet shows the change between the two versions as a list of changed items, and the number of items of this project that cite changed text and would become suspect (SCR-SET-04).
4. The person clicks Move pin; the pin is written and the change is committed with the acting alias (SCR-SET-04).
5. The sheet offers Show suspects, which opens the suspects of the project (SCR-TRC-03).

**Alternatives and exceptions.**

- **2a** the chosen version is older than the pin → the sheet warns that this moves backwards and asks for confirmation.
- **4a** the project has uncommitted changes → the sheet says so and does not write.
- **3a** the diff cannot be computed → the failing command is shown (DLG-CMN-04).

**Postconditions and record.** The pin names the chosen upstream version; the suspect count is known; the move is recorded.

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** `sio-docs repin --all --tier specification` in the project (UXQ-1 notes there is no `sio pin set`); `sio-docs suspects` lists what became suspect.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-INIT-07 Adopt a graduated VibeItOut prototype { #uc-init-07 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-SOLO | prototype-analyst agent (not built yet) | — | [DLG-INIT-02](#dlg-init-02), [SCR-INIT-01](#scr-init-01) | — |

**Serves.** [F-INIT-3](../definition/features/initialize.md#f-init-3-start-a-prototype-and-adopt-a-graduated-one) · **Satisfies.** F-INIT-3.AC5

**Goal.** Take a prototype that VibeItOut graduated and turn its documents and history into features and requirements of the new SpecItOut projects, with gates restored.

**Preconditions.** _To write._

**Trigger.** The person chooses Adopt prototype in the Workspace manager on a graduated prototype.

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-INIT-08 Start a new prototype { #uc-init-08 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-PROTO | — | — | [DLG-INIT-03](#dlg-init-03), [SCR-VIBE-01](vibe.md#scr-vibe-01) | — |

**Serves.** [F-INIT-3](../definition/features/initialize.md#f-init-3-start-a-prototype-and-adopt-a-graduated-one) · **Satisfies.** F-INIT-3.AC1, F-INIT-3.AC2, F-INIT-3.AC3, F-INIT-3.AC4

**Goal.** Describe an idea in a paragraph, create a prototype from it and continue in VibeItOut.

**Preconditions.**

1. The prerequisites are ok; the VibeItOut plugin is available (UC-SET-01).

**Trigger.** The person chooses File > New Project > Prototype… (⌥⇧⌘N) in SpecItOut (DLG-INIT-03).

**Main success scenario.**

1. The New prototype sheet opens with name, folder, kind, language, platform, template and the description field (DLG-INIT-03).
2. The person types the name and chooses the folder; the sheet shows the repository, `<name>.docs` worktree and branches that will be made (DLG-INIT-03).
3. The person chooses kind, language, platform and template; the template list is the same as in UC-INIT-02 (DLG-INIT-03).
4. The person types the description paragraph; it will be stored word for word as the prototype's first source, SRC-1 (DLG-INIT-03).
5. The person chooses the forge: Create a GitHub repository (owner, name, visibility shown) or Stay local (DLG-INIT-03).
6. The plan line at the foot of the sheet lists the repository, the worktree and the branches; Show full dry run lists every file (DLG-INIT-03).
7. The person confirms the plan in the sheet and clicks Create (DLG-INIT-03).
8. The prototype is created; it is added to the workspace with the VibeItOut plugin enabled; the sheet offers Open in VibeItOut (DLG-INIT-03).
9. The person clicks Open in VibeItOut; SpecItOut opens `vibeitout://open?project=<folder>`; the prototype window opens on the Prompt view (APP-7, SCR-VIBE-01).

**Alternatives and exceptions.**

- **1a** the description is empty → Create is disabled; the field says the description becomes the prototype's first source.
- **5a** no GitHub account → Create a GitHub repository offers Add account (UC-SET-05) and the sheet falls back to Stay local.
- **9a** VibeItOut is not installed → the prototype opens read-only in SpecItOut with the terminal command `vio run play` and an Install hint (APP-7).
- **7a** the folder already holds a git repository → the sheet offers Adopt this repository (`--existing`), which requires it to be clean.
- **7b** creation fails → the report lists what exists and Retry (DLG-CMN-04).

**Postconditions and record.** The prototype repository, its `docs` worktree and `issues` branch exist; SRC-1 holds the description verbatim; the prototype is in the workspace; control is with VibeItOut.

**Gate.** There is no gate; the person confirms the plan in the sheet (UXR-INIT-001).

**Without the app.** `vio init --name ShotList-Prototype --layout prototype --dir ~/Projects/ShotList-Prototype --impl-kind app --description '…'` (dry run) then `--apply`; `vio issues forge --create github --owner O --name N --private`.

**UX requirements.** _To link._ · **Sources.** _To cite._

## Flows

### FL-INIT-01 Initialize a product { #fl-init-01 }

Use case [UC-INIT-01](#uc-init-01), [UC-INIT-02](#uc-init-02), [UC-INIT-03](#uc-init-03) · screens [SCR-INIT-01](#scr-init-01), [DLG-GATE-01](dialogs.md#dlg-gate-01)

**Flow chart.**

```mermaid
flowchart TD
  N1(["New product"])
  N2["Choose layout: federated, consolidated or standalone"]
  N3["Answer kind, language, platform, template and design tier"]
  N4["Dry run: sio init without --apply"]:::agent
  N5{"Plan has errors?"}
  N6[["Confirm the plan (Initialize gate)"]]:::gate
  N7["Apply: sio init --apply"]:::agent
  N8{"Forge: create, connect or stay local?"}
  N9["Create or connect the forge repositories"]
  N10(["Projects appear in the sidebar"]):::done
  N11(["Nothing written"]):::done
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N4 --> N5
  N5 -- "yes" --> N2
  N5 -- "no" --> N6
  N6 -- "confirmed" --> N7
  N6 -- "declined" --> N11
  N7 --> N8
  N8 -- "create or connect" --> N9
  N8 -- "local" --> N10
  N9 --> N10
  classDef gate fill:#1d1d1f,color:#fff,stroke:#1d1d1f
  classDef agent fill:#fff3d6,stroke:#f0c46b,color:#7a4b00
  classDef done fill:#ddf3e4,stroke:#1a7f37,color:#1a7f37
```

**Sequence.** _To draw, if the task crosses the app boundary._

**Notes.** The path from the first answer to the project in the sidebar. The dry run and the confirmation sit before the apply, and a declined plan leaves nothing behind.

## Screens and dialogs

### DLG-INIT-02 Adopt prototype { #dlg-init-02 }

**Kind:** Sheet · **Use cases:** [UC-INIT-07](#uc-init-07) · **Status:** stub

**Purpose.** Placeholder for adopting a graduated prototype (Later).

**Mockup.** _To draw._

**States.** _Empty · loading · populated · error · read-only._

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Prototype and target | the graduated prototype and the SpecItOut repositories created at graduation | to be designed (UC-INIT-07) |

</div>

**Entry and exit.**

- entry: Adopt prototype on a graduated prototype in the Workspace manager

### DLG-INIT-03 New prototype { #dlg-init-03 }

**Kind:** Sheet · **Use cases:** [UC-INIT-08](#uc-init-08), [UC-VIBE-01](vibe.md#uc-vibe-01) · **Status:** draft

**Purpose.** Started from SpecItOut's File menu, this sheet creates a prototype from an idea and hands over to VibeItOut. The description is kept word for word as the prototype's first source.

**Mockup.**

```mockitdown
import SwiftUI
@Screen(title: "New prototype", id: "DLG-INIT-03", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  Text("New prototype").font(.title3)
  Form {
    TextField("Name", text: "ShotList-Prototype").id("E1").callout(1, alignment: .topTrailing)
    LabeledContent("Folder") { HStack { Text("~/Projects/ShotList-Prototype").font(.callout); Spacer(); Button("Choose…") } }.id("E2").callout(2, alignment: .topTrailing)
    Picker("Kind", selection: "app") { Text("app"); Text("library"); Text("cli"); Text("service") }
    HStack { Picker("Language", selection: "swift") { Text("swift") }; Picker("Platform", selection: "macos") { Text("macos") }; Picker("Template", selection: "swift-app") { Text("swift-app") } }.id("E3").callout(3, alignment: .topTrailing)
  }
  Text("Describe the idea").font(.headline)
  TextEditor(text: "A shot list for a film shoot: scenes, shots, takes and status. A script supervisor ticks off takes on an iPad on set and sees which shots remain.").frame(height: 90).id("E4").callout(4, alignment: .topTrailing).ref("F-INIT-3.AC1")
  Text("Stored word for word as the prototype's first source, SRC-1.").font(.caption).foregroundStyle(.secondary)
  Text("Forge").font(.headline)
  RadioGroup("Forge", selection: "github") { RadioButton("Create a GitHub repository (ana-films/ShotList-Prototype, private)"); RadioButton("Stay local") }.id("E5").callout(5, alignment: .topTrailing)
  Text("Plan: repository, ShotList-Prototype.docs worktree on branch docs, branch issues, CLAUDE.md, .claude/settings.json enabling vibeitout").font(.caption).foregroundStyle(.secondary).id("E6").callout(6, alignment: .topTrailing).ref("F-INIT-3.AC2")
  HStack { Spacer(); Button("Cancel"); Button("Create and open in VibeItOut").buttonStyle(.borderedProminent).id("E7").callout(7, alignment: .top) }
}
.padding(16)
.frame(width: 600)
```

**States.**

- state empty description: no description → Create is disabled and the field says what it is for
- state existing repository: the folder holds a repository → the sheet offers Adopt this repository (`--existing`) if it is clean

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Name | free text | becomes the repository and project name; unique in the folder |
| Folder | a folder chosen with the system panel | the repository is made as a folder of this name; the `<name>.docs` worktree is made beside it |
| Kind, language, platform, template | the same template matching as the Initialize wizard | the template list is limited to those that match the first three choices |
| Description | a paragraph | required; stored word for word as the prototype's first source SRC-1 (`--description`) |
| Forge | GitHub account and visibility | Create a GitHub repository (owner, name and visibility shown) or Stay local; without an account the first choice offers Add account |
| Plan line | the dry run of `vio init` | the repository, worktree and branches; Show full dry run lists every file |
| Create and open in VibeItOut | the answers | creates the prototype, adds it to the workspace and opens `vibeitout://open` (APP-7); when VibeItOut is not installed the prototype opens read-only here with the command that continues |

</div>

**Entry and exit.**

- entry: File > New Project > Prototype… (⌥⇧⌘N) in SpecItOut; also New prototype in the Workspace manager

### SCR-INIT-01 Initialize wizard and dry run { #scr-init-01 }

**Kind:** Window · **Use cases:** [UC-INIT-01](#uc-init-01), [UC-INIT-02](#uc-init-02), [UC-INIT-03](#uc-init-03), [UC-INIT-05](#uc-init-05), [UC-INIT-07](#uc-init-07) · **Status:** draft

**Purpose.** One window for initializing a product or an implementation project: answers on the left steps, the dry run as the plan, and the confirmation as a gate. Nothing is written before the person confirms.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Initialize wizard and dry run", id: "SCR-INIT-01", device: .fit, chrome: "macos")

struct PlanRepo: View {
  var name: String
  var branches: String
  var files: [String]
  var body: some View {
    VStack(alignment: .leading, spacing: 2) {
      HStack { Label(name, systemImage: "folder"); Spacer(); Text(branches).font(.caption).foregroundStyle(.secondary) }
      ForEach(files) { f in Text("  + " + f).font(.caption).monospaced().foregroundStyle("#2f9e44") }
    }
    .padding(.vertical, 3)
  }
}

HStack(alignment: .top, spacing: 0) {
  VStack(alignment: .leading, spacing: 10) {
    Text("New product").font(.headline)
    Label("1  Product and layout", systemImage: "checkmark.circle")
    Label("2  Kind, language, platform, template", systemImage: "checkmark.circle")
    Label("3  Design tier", systemImage: "checkmark.circle")
    Label("4  Plan", systemImage: "circle.fill").foregroundStyle("#1c7ed6")
    Label("5  Forge", systemImage: "circle")
  }
  .padding(14).frame(width: 230).id("E1").callout(1, alignment: .topTrailing)
  Divider()
  VStack(alignment: .leading, spacing: 10) {
    Text("Plan: nothing is written until you confirm").font(.title3)
    Form {
      LabeledContent("Product") { Text("CallSheet") }
      LabeledContent("Layout") { Picker("Layout", selection: "federated") { Text("federated") }.labelsHidden() }
      LabeledContent("Design tier") { Picker("Design", selection: "yes") { Text("yes") }.labelsHidden() }
      LabeledContent("Implementation") { Text("app · swift · macos · template swift-app") }
    }
    .id("E2").callout(2, alignment: .topTrailing).ref("F-INIT-1.AC3")
    Text("sio init --name CallSheet --layout federated --dir ~/Projects/CallSheet --design yes --impl-kind app --lang swift --platform macos --template swift-app").font(.caption).monospaced().foregroundStyle(.secondary)
    Banner(title: "1 warning", message: "~/Projects/CallSheet exists and is empty; it will be used.")
    List {
      PlanRepo(name: "CallSheet-Definition", branches: "main · docs · issues", files: [".specitout/sdd.json", ".specitout/docs.json", "definition/areas.md", "site.yml"])
      PlanRepo(name: "CallSheet-Design", branches: "main · issues", files: [".specitout/sdd.json", "design/areas.md"])
      PlanRepo(name: "CallSheet-Spec", branches: "main · issues", files: [".specitout/sdd.json", "specification/areas.md"])
      PlanRepo(name: "CallSheet-macOS", branches: "main · issues", files: [".specitout/sdd.json", "Package.swift", ".claude/settings.json"])
    }
    .id("E3").callout(3, alignment: .topTrailing).ref("F-INIT-1.AC2")
    HStack {
      Text("4 repositories · 14 files · 7 branches").font(.caption).foregroundStyle(.secondary)
      Spacer()
      Button("Back").id("E4").callout(4, alignment: .top)
      Button("Confirm and apply…").buttonStyle(.borderedProminent).id("E5").callout(5, alignment: .top).ref("F-INIT-1.AC1")
    }
  }
  .padding(14).frame(width: 650)
}
.frame(width: 920)
```

**States.**

- state computing: the dry run is running → the Plan shows a spinner
- state error in plan: the dry run reports an error → the Plan shows it in red and Confirm is disabled
- state applying: the apply runs → progress per repository; Cancel stops after the current repository and lists what exists
- state failed: a step failed → what was created and what not, Retry from this step and Show log (DLG-CMN-04)
- state done: all created → 'CallSheet is ready' with Open definition, Open the implementation project and Close; the forge step follows (UC-SET-05)

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Steps | the wizard's steps: Product and layout, Kind language platform template, Design tier, Plan, Forge | a checkmark for answered steps; click a done step to go back |
| Answers | name, folder, layout (federated, consolidated, standalone), design tier (yes, no, automatic), implementation kind, language, platform, template | the matching templates are listed with the reason each matches; the command that the answers make is shown below |
| Plan | the dry run of `sio init` | repositories as groups with branches and the files to be created; warnings first; a warning that is an error disables Confirm |
| Back | the previous step | recomputes the plan after the answers change |
| Confirm and apply… | the plan | opens the gate sheet with the plan as evidence (DLG-GATE-01); after the decision the apply runs and shows each repository as it is created |

</div>

**Entry and exit.**

- entry: File > New Product…, Initialize… in the Workspace manager, or New Implementation Project (UC-INIT-02)
- Return advances; Esc asks before closing if answers were typed

### SCR-INIT-02 Domain registry { #scr-init-02 }

**Kind:** View · **Use cases:** [UC-INIT-04](#uc-init-04), [UC-INIT-05](#uc-init-05) · **Status:** stub

**Purpose.** Placeholder for the domain registry (V2).

**Mockup.** _To draw._

**States.** _Empty · loading · populated · error · read-only._

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Registry | the domain project's codes, components, consumers and roles by alias | to be designed (UC-INIT-04, UC-INIT-05) |

</div>

**Entry and exit.**

- entry: a domain project in the sidebar

## UX requirements

### UXR-INIT-001 Every initialization shows its dry run first { #uxr-init-001 }

Initialization creates many repositories at once; a wrong layout is costly to undo. The plan is seen and confirmed first.

| | Statement |
|---|---|
| C1 | Every initialization (product, implementation project, prototype) MUST run the client's dry run and show the plan before anything is written. |
| C2 | The apply MUST run only after a person confirms the plan; an agent MUST NOT apply it on its own. |
| C3 | The confirmation MUST be recorded with the person's alias and the time. |
| V1 | Run each initialization with the folder watched; no file or branch appears before Confirm. |
| V2 | The recorded confirmation names the alias and the plan it confirmed. |
