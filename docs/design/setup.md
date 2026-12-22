# Workspace and app setup

**App:** SpecItOut · **Stage:** Throughout · **Personas:** 

## Use cases

### UC-SET-01 First launch: check prerequisites and configure { #uc-set-01 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-ADM | — | — | [SCR-SET-01](#scr-set-01), [DLG-CMN-04](dialogs.md#dlg-cmn-04) | [FL-SET-01](#fl-set-01) |

**Serves.** [F-SET-1](../definition/features/setup.md#f-set-1-check-and-fix-the-machines-prerequisites) · **Satisfies.** F-SET-1.AC1, F-SET-1.AC2, F-SET-1.AC3, F-SET-1.AC4, F-SET-1.AC5

**Goal.** Confirm that git, the agent CLI, python, the plugins, the plugin clients and the vault are present and correct, and fix what is missing, in one sitting.

**Preconditions.**

1. SpecItOut starts on this machine for the first time, or the person chooses Setup checklist from the Help menu.

**Trigger.** The app opens the Welcome and setup checklist window instead of a workspace (SCR-SET-01).

**Main success scenario.**

1. The window lists every prerequisite as a row with its state, the version found and why it is needed; checks run while it is open (SCR-SET-01).
2. The person reads the first row that is not ok; its Fix button shows the exact command or settings change (SCR-SET-01).
3. The person clicks Fix; a confirmation shows the command and where it runs, and the person clicks Run (SCR-SET-01).
4. The command output streams in the row's detail; when it ends the row is checked again and turns ok (SCR-SET-01).
5. The person repeats S2 to S4 for each remaining row, or leaves rows they do not need yet (SCR-SET-01).
6. When no required row is open the person clicks Continue; the app goes on to the workspace step (FL-SET-01, SCR-SET-02).

**Alternatives and exceptions.**

- **1a** the vault is missing or unreachable → the row says which vault functions are unavailable; Continue stays enabled.
- **3a** the command fails → the failing command and its output are shown with Retry and Show log (DLG-CMN-04, PAT-5).
- **2a** the agent CLI or a plugin needs an installation the app cannot do itself (an account sign-in) → the row shows the steps for the person and a Check again button.
- **1b** a plugin is enabled at user level → the row is flagged with the settings change that removes it and enables the plugin only in the projects that need it (UC-SET-09).

**Postconditions and record.** Every required prerequisite is ok, or the person has seen what is unavailable and why; nothing was installed or changed without a Run click.

**Gate.** There is no gate; the person's click on Run is the consent for each command.

**Without the app.** `claude --version`, `git --version`, `python3 --version`, `sio --version`, `sio env` and `sio-vault stats` show each state; plugins are installed with `claude plugin install sio-vault@specitout-plugins` and enabled per project in `.claude/settings.json`.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-SET-02 Create a workspace { #uc-set-02 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-ADM | — | — | [SCR-SET-02](#scr-set-02), [DLG-SET-01](#dlg-set-01) | [FL-SET-01](#fl-set-01) |

**Serves.** [F-SET-2](../definition/features/setup.md#f-set-2-workspaces-and-the-projects-in-them) · **Satisfies.** F-SET-2.AC1

**Goal.** Group the projects one person works on into a named workspace on this machine.

**Preconditions.**

1. The prerequisites are ok (UC-SET-01).

**Trigger.** The person clicks New workspace in the Workspace manager (SCR-SET-02), or File > New Workspace (⌥⌘N).

**Main success scenario.**

1. The New workspace sheet opens with a name field and a Choose folder button for the folder that holds the projects (DLG-SET-01).
2. The person types a name and optionally chooses a folder; the sheet shows how many projects it finds below that folder (DLG-SET-01).
3. The person clicks Create; the workspace is added to the list and opened (SCR-SET-02).
4. If a folder was chosen, the Add projects sheet opens with the scan result (UC-SET-03, DLG-SET-02).

**Alternatives and exceptions.**

- **2a** the name is already used → the Create button stays disabled and the field says why.
- **2b** no folder is chosen → the workspace is created empty and the manager offers Add projects.
- **3a** the workspace list cannot be written → the sheet stays open with the error and Retry (DLG-CMN-04).

**Postconditions and record.** A workspace exists in the suite's shared store; every app of the suite lists it; no repository is touched.

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** There is none; workspaces are kept by the apps (the shared core) in `~/.claude/specitout-workspaces.json`.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-SET-03 Add existing projects to a workspace { #uc-set-03 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-ADM | — | — | [DLG-SET-02](#dlg-set-02), [DLG-SET-03](#dlg-set-03) | [FL-SET-01](#fl-set-01) |

**Serves.** [F-SET-2](../definition/features/setup.md#f-set-2-workspaces-and-the-projects-in-them) · **Satisfies.** F-SET-2.AC2, F-SET-2.AC3, F-SET-2.AC4

**Goal.** Find the repositories under a folder that carry `.specitout/sdd.json` and add them to the workspace with their kinds and pins.

**Preconditions.**

1. A workspace is open.

**Trigger.** The person clicks Add projects in the Workspace manager (SCR-SET-02), or drags a folder onto the sidebar.

**Main success scenario.**

1. The Add projects sheet asks for a folder and scans it to a depth of four levels; each repository with `.specitout/sdd.json` becomes a row (DLG-SET-02).
2. Each row shows the project name, its kind (a prototype, or definition, design, specification, implementation), its tiers and pin, and its plugin state: ok, missing, both or user-level (DLG-SET-02).
3. The person ticks the rows to add; rows already in the workspace are shown ticked and disabled (DLG-SET-02).
4. For a row with a plugin flag, the person clicks Fix; Enable plugin for project opens (DLG-SET-03, UC-SET-09).
5. The person clicks Add; the projects appear in the sidebar under Products or Prototypes (SCR-SHELL-02).

**Alternatives and exceptions.**

- **1a** nothing is found → the sheet says so and offers Choose another folder and Initialize a project (UC-INIT-01).
- **2a** `sdd.json` cannot be read or has no `kind` → the row is shown with the reason, cannot be ticked and offers Show file.
- **2b** the project lists more than one kind that mixes `prototype` with another → the row is flagged: a project has one workflow (UC-SET-09).
- **5a** a project is added that needs a plugin the person did not fix → it is added with its flag shown in the sidebar; its agent sessions do not start until it is fixed.

**Postconditions and record.** The workspace lists each chosen project with its kind; nothing in any repository changed.

**Gate.** There is no gate; adding is a local, reversible choice (UC-SET-10).

**Without the app.** `find <folder> -name sdd.json -path '*/.specitout/*'`, then `sio env --project <dir>` for the kind, tiers and pin of each.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-SET-04 Switch workspace or project context { #uc-set-04 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| All personas | — | — | [SCR-SHELL-01](shell.md#scr-shell-01), [SCR-SHELL-02](shell.md#scr-shell-02), [DLG-SHELL-03](shell.md#dlg-shell-03) | — |

**Serves.** [F-SET-2](../definition/features/setup.md#f-set-2-workspaces-and-the-projects-in-them) · **Satisfies.** F-SET-2.AC7

**Goal.** Move between workspaces and projects without losing the place held in each.

**Preconditions.**

1. Two or more workspaces exist, or a workspace has two or more projects.

**Trigger.** The person chooses a workspace or a project in the toolbar's context control, or in the sidebar, or presses ⌘K and types its name (SCR-SHELL-01).

**Main success scenario.**

1. The context menu lists workspaces, then the projects of the current one with their kind and the number of waiting decisions (DLG-SHELL-03).
2. The person chooses a workspace; the window shows that workspace's sidebar, inbox and agents (SCR-SHELL-02).
3. The window restores the view, the selected item and the scroll position last used in that workspace (SCR-SHELL-01).
4. The person chooses a project; the content shows that project's view that was last open.

**Alternatives and exceptions.**

- **2a** the last project of that workspace was removed or moved → the window opens on the inbox with a note.
- **2b** agent sessions are running in the workspace left → they keep running and show in the sidebar's Agents section of the other workspace only as a count (UXD-3).

**Postconditions and record.** Each workspace and project keeps its place; the last workspace is reopened at the next launch.

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** There is none; context is kept by the apps.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-SET-05 Connect a forge and store the agent token { #uc-set-05 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-ADM | — | — | [SCR-SET-03](#scr-set-03), [DLG-CMN-04](dialogs.md#dlg-cmn-04) | [FL-SET-01](#fl-set-01) |

**Serves.** [F-SET-3](../definition/features/setup.md#f-set-3-connect-a-forge-and-keep-its-token-safe) · **Satisfies.** F-SET-3.AC1, F-SET-3.AC2, F-SET-3.AC3, F-SET-3.AC4, F-SET-3.AC5, F-SET-3.AC6

**Goal.** Let `sio` sync a project's issues with GitHub or Gitea using a scoped token that only the Keychain holds.

**Preconditions.**

1. A workspace with the project is open; the person has an account on the forge and can create a token with issue and repository scopes.

**Trigger.** The person opens Settings > Accounts and forges and clicks Add account (⌘, ) (SCR-SET-03).

**Main success scenario.**

1. The person chooses GitHub or Gitea; for Gitea the host and API base are asked (SCR-SET-03).
2. The person pastes the token into the secure field; the field never shows it again (SCR-SET-03).
3. The person clicks Verify; the app calls the forge with the token and shows the account it acts as and its scopes (SCR-SET-03).
4. The person clicks Save; the token goes into the Keychain and the account row shows only its name and 'Keychain' (SCR-SET-03).
5. The person selects a project in the accounts list's Projects column and chooses its forge: this account, none, or decline; for a project without a repository, Create repository shows owner, name and visibility (SCR-SET-03).
6. The person confirms; the project's forge is set and a sync runs (SCR-SET-03).
7. For a project whose issues are only on the local branch, Move issues to the forge shows the dry run of what would be created and remapped; the person clicks Apply (SCR-SET-03).

**Alternatives and exceptions.**

- **3a** the token is rejected or lacks a scope → the account is not saved; the failing call and the missing scope are shown (DLG-CMN-04, PAT-5).
- **5a** the person chooses Decline → the project records that the forge was declined and the app stops asking.
- **6a** the forge repository name is taken → the sheet says so and suggests the next free name.
- Later — the token expires → the account row turns red; the inbox shows 'Token for <account> stopped working' with Replace token.

**Postconditions and record.** The token exists only in the Keychain; `sdd.json` holds only the forge, owner and repository; issues sync through `sio`.

**Gate.** There is no gate; the click on Create repository, Apply and Save is the consent.

**Without the app.** `sio config set tokens.<account> keychain:<account>` (after storing the token with `security add-generic-password`), `sio issues forge --create github --owner O --name N --private`, `sio issues migrate --to github --owner O --repo N` (dry run) then `--apply`, `sio issues sync`.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-SET-06 Manage roles and identities for a project { #uc-set-06 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-ADM | — | — | [SCR-SET-04](#scr-set-04) | — |

**Serves.** [F-SET-4](../definition/features/setup.md#f-set-4-roles-identities-and-the-organizations-people) · **Satisfies.** F-SET-4.AC1, F-SET-4.AC3, F-SET-4.AC4

**Goal.** Say who holds which role in a project, by handle, with real identities kept private.

**Preconditions.**

1. A project is in the workspace; the person holds the right to change `sdd.json`.

**Trigger.** The person chooses Project settings from the project's context menu or ⌥⌘, in the sidebar (SCR-SET-04).

**Main success scenario.**

1. The sheet lists the roles of the project (Product Owner, Architect, Scrum Master, Developer, Reviewer, QA, Designer) with the handles that hold each (SCR-SET-04).
2. The person clicks the plus beside a role and types or chooses a handle from the organization's aliases (SCR-SET-04).
3. The person removes a handle with the minus beside it; a role may be left empty if the project does not use it (SCR-SET-04).
4. The footer shows the change to `sdd.json` as a diff (SCR-SET-04).
5. The person clicks Save; the change is committed with the acting alias (SCR-SET-04).
6. The sheet shows the roles the signed-in alias now holds; these are the choices of Acting as (APP-6).

**Alternatives and exceptions.**

- **2a** the handle is not in the organization's aliases → the field offers Add alias, which opens the organization pane (SCR-SET-06).
- **5a** no handle is left on a role that the project's review policy requires → the Save button names the gate that would have no decider and stays disabled.
- **5b** the commit fails → the failing command and its output are shown (DLG-CMN-04).

**Postconditions and record.** `sdd.json` lists the handles per role; the commit records who changed them; no real name or email is written.

**Gate.** A signed approval for role changes comes later (UC-SET-12).

**Without the app.** Edit `roles` in `.specitout/sdd.json` and commit; there is no `sio roles` command yet (UXQ-1).

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-SET-07 Configure agent hosts, models and delegation { #uc-set-07 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-ADM | — | — | [SCR-SET-03](#scr-set-03) | — |

**Serves.** [F-SET-5](../definition/features/setup.md#f-set-5-agent-hosts-models-preferences-and-process-policy) · **Satisfies.** F-SET-5.AC1, F-SET-5.AC2, F-SET-5.AC3

**Goal.** Choose the agent CLI per project, the model per agent and task, and which functions are delegated, and be sure sessions start only where it is safe.

**Preconditions.**

1. The agent CLI is installed (UC-SET-01).

**Trigger.** The person opens Settings > Agents and models (⌘, ) (SCR-SET-03).

**Main success scenario.**

1. The tab lists the agent CLIs found (Claude Code, Qwen Code, OpenCode) with the version, and the default host for each project (SCR-SET-03).
2. The person chooses a host for a project; the tab shows the folder in which its sessions will start (the project's folder) and whether the CLI has accepted it as trusted (SCR-SET-03).
3. The agents table lists each agent with its model; the person changes a model from the list of models the host offers (SCR-SET-03).
4. The delegation table lists the functions that run in their own session and the model each uses; the person turns a function on or off (SCR-SET-03).
5. The person clicks Apply; the changes are written through the clients (SCR-SET-03).

**Alternatives and exceptions.**

- **2a** the folder is not trusted yet → the row says the agent is waiting for the person to answer in the terminal, and the app sends no prompt until it is answered (UXR-SET-002).
- **2b** no project folder applies (no project is open) → sessions start in `~/.specitout`; never in the home folder (UXR-SET-002).
- **5a** a model is not offered by the host → the row is flagged and Apply names it.

**Postconditions and record.** Each project and agent has a host and a model; delegated functions are listed; sessions start in the project folder.

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** `sio config show`, `sio config set models.<agent> <model>`, `sio-delegate list`, `sio-delegate model <function> <model>`.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-SET-08 Set preferences { #uc-set-08 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| All personas | — | — | [SCR-SET-03](#scr-set-03) | — |

**Serves.** [F-SET-5](../definition/features/setup.md#f-set-5-agent-hosts-models-preferences-and-process-policy) · **Satisfies.** F-SET-5.AC4

**Goal.** Make the suite look, notify and behave as the person likes, once for every app.

**Preconditions.**

1. Any app of the suite is running.

**Trigger.** The person presses ⌘, (SCR-SET-03).

**Main success scenario.**

1. Settings opens on General: appearance (system, light, dark), default view per role, sitting reminder interval, and what Acting as starts with (SCR-SET-03).
2. On Notifications the person chooses which events notify: decisions waiting, agent question, run failed, suspect on my item; and quiet hours (SCR-SET-03).
3. On Terminal the person chooses the font, size, colors and the shell for plain terminal tabs (SCR-SET-03).
4. Every change applies at once; there is no Apply button for these tabs (SCR-SET-03).

**Alternatives and exceptions.**

- **4a** macOS notification permission is not granted → the tab shows a banner with Open System Settings; the choices are kept.
- **1a** another app of the suite is running → it adopts the change within five seconds.

**Postconditions and record.** The preferences are stored once per person; every app of the suite uses them.

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** There is none; preferences belong to the apps.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-SET-09 Enable the plugin for a project that lacks it { #uc-set-09 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-ADM | — | — | [DLG-SET-03](#dlg-set-03), [DLG-CMN-04](dialogs.md#dlg-cmn-04) | [FL-SET-01](#fl-set-01) |

**Serves.** [F-SET-2](../definition/features/setup.md#f-set-2-workspaces-and-the-projects-in-them) · **Satisfies.** F-SET-2.AC4, F-SET-2.AC5

**Goal.** Make a project use exactly the plugin its kind requires, with the person's consent to the exact change.

**Preconditions.**

1. A project has `.specitout/sdd.json` and a plugin flag: the required plugin is missing, both are enabled, or one is enabled at user level.

**Trigger.** The person clicks the flag in the sidebar, in the Workspace manager or in Add projects (SCR-SET-02, DLG-SET-02).

**Main success scenario.**

1. Enable plugin for project opens with the project, its kind, the plugin required (`vibeitout@specitout-plugins` for kind prototype, `specitout@specitout-plugins` for any other kind) and the problem found (DLG-SET-03).
2. The sheet shows the exact change to `.claude/settings.json` as a diff: the plugin to enable and, if both were enabled, the one to remove; a user-level enable is shown as a change to `~/.claude/settings.json` that needs its own checkbox (DLG-SET-03).
3. The sheet states that the change takes effect in a new agent session and that sessions already running keep their plugin (DLG-SET-03).
4. The person ticks 'I agree to this change' and clicks Apply (DLG-SET-03).
5. The file is written; the flag disappears; running sessions of the project are listed with Restart (DLG-SET-03).

**Alternatives and exceptions.**

- **2a** the project's `kind` is a list that mixes `prototype` with another kind → no change is offered; the sheet explains that a project has one workflow and links to the manifest.
- **4a** the person clicks Cancel → nothing is written and the flag stays.
- **5a** the file cannot be written or is not valid JSON → the error is shown with Show file (DLG-CMN-04).
- **2b** the project is a SpecItOut project but its marketplace is not registered at user level → the sheet shows the command that registers it, as its own step.

**Postconditions and record.** The project's settings enable exactly the required plugin and not the other; the change is not committed unless the person chooses 'Commit with message'.

**Gate.** The agreement checkbox is the consent; the app never changes plugin settings silently.

**Without the app.** Edit `.claude/settings.json` so `enabledPlugins` has `specitout@specitout-plugins` (or `vibeitout@specitout-plugins` for a prototype) and not the other; start a new session.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-SET-10 Remove a project or close a workspace { #uc-set-10 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-ADM | — | — | [SCR-SET-02](#scr-set-02), [DLG-CMN-03](dialogs.md#dlg-cmn-03) | — |

**Serves.** [F-SET-2](../definition/features/setup.md#f-set-2-workspaces-and-the-projects-in-them) · **Satisfies.** F-SET-2.AC6

**Goal.** Take a project out of the local working set, or close a workspace, without touching any repository.

**Preconditions.**

1. A workspace has the project, or the workspace is to be closed.

**Trigger.** The person selects a project in the Workspace manager and clicks Remove from workspace, or selects a workspace and clicks Close workspace (SCR-SET-02).

**Main success scenario.**

1. A confirmation names what will happen: the entry is removed from this machine's list; the repository, branches and issues stay (DLG-CMN-03).
2. If agent sessions are running in the project, the confirmation lists them and says they will be ended (DLG-CMN-03).
3. The person clicks Remove; the project leaves the list and the sidebar (SCR-SET-02).

**Alternatives and exceptions.**

- **2a** an agent is waiting for the person → the confirmation names it and offers Answer first.
- **3a** the person clicks Cancel → nothing changes.
- **1a** the last workspace is closed → the app opens the Welcome window (SCR-SET-01).

**Postconditions and record.** The entry is gone from the shared workspace store; the repository is byte-for-byte unchanged.

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** There is none; to delete the repository use the file system or the forge.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-SET-11 Configure express lanes and the review policy per gate { #uc-set-11 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-ADM | — | — | [SCR-SET-03](#scr-set-03), [SCR-SET-05](#scr-set-05) | — |

**Serves.** [F-SET-5](../definition/features/setup.md#f-set-5-agent-hosts-models-preferences-and-process-policy) · **Satisfies.** F-SET-5.AC5

**Goal.** Turn lanes on stage by stage, set each gate to required or automatic, and pick the preset (standard, fast-track, full-automatic) per workspace, product and change type, with the client's warnings.

**Preconditions.** _To write._

**Trigger.** The person opens Settings > Process policy.

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-SET-12 Set up signed decisions and approve role changes { #uc-set-12 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-ADM | — | — | [SCR-SET-04](#scr-set-04) | — |

**Serves.** [F-SET-4](../definition/features/setup.md#f-set-4-roles-identities-and-the-organizations-people) · **Satisfies.** F-SET-4.AC6

**Goal.** Map handles to SSH signing keys so that a role or signer change needs a signed approval from an existing Architect or Product Owner.

**Preconditions.** _To write._

**Trigger.** The person opens Project settings and turns on signed decisions.

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-SET-13 Manage the organization's people by alias { #uc-set-13 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-ADM | — | — | [SCR-SET-06](#scr-set-06) | — |

**Serves.** [F-SET-4](../definition/features/setup.md#f-set-4-roles-identities-and-the-organizations-people) · **Satisfies.** F-SET-4.AC2

**Goal.** Keep the private organization metadata (alias, global roles, per-project overrides, token references) that every document cites by alias.

**Preconditions.** _To write._

**Trigger.** The person opens Settings > Organization.

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-SET-14 Set a project's documentation-site audience { #uc-set-14 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-ADM | — | — | [SCR-SET-04](#scr-set-04) | — |

**Serves.** [F-SET-4](../definition/features/setup.md#f-set-4-roles-identities-and-the-organizations-people) · **Satisfies.** F-SET-4.AC5

**Goal.** Choose public, internal or public-site per project; publishing refuses to make a private repository public.

**Preconditions.** _To write._

**Trigger.** The person opens Project settings and the Audience control.

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-SET-15 Configure model pricing for cost estimates { #uc-set-15 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-ADM | — | — | [SCR-SET-03](#scr-set-03) | — |

**Serves.** [F-SET-5](../definition/features/setup.md#f-set-5-agent-hosts-models-preferences-and-process-policy) · **Satisfies.** F-SET-5.AC6

**Goal.** Enter USD per million tokens per model so cost views show money estimates as well as tokens.

**Preconditions.** _To write._

**Trigger.** The person opens Settings > Pricing.

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

## Flows

### FL-SET-01 First launch { #fl-set-01 }

Use case [UC-SET-01](#uc-set-01), [UC-SET-02](#uc-set-02), [UC-SET-03](#uc-set-03), [UC-SET-09](#uc-set-09), [UC-SET-05](#uc-set-05) · screens [SCR-SET-01](#scr-set-01), [DLG-CMN-04](dialogs.md#dlg-cmn-04), [SCR-SET-02](#scr-set-02), [DLG-SET-01](#dlg-set-01), [DLG-SET-02](#dlg-set-02), [DLG-SET-03](#dlg-set-03), [SCR-SET-03](#scr-set-03)

**Flow chart.**

```mermaid
flowchart TD
  N1(["App opens for the first time"])
  N2["Check prerequisites"]
  N3{"Prerequisites ok?"}
  N4["Fix each row with consent, check again"]
  N5{"Workspace exists?"}
  N6["Create the workspace"]
  N7["Scan and add projects"]
  N8{"Project found and added?"}
  N9{"Plugin enabled correctly for each?"}
  N10["Enable the right plugin with consent"]
  N11{"Forge connected?"}
  N12["Add account, store token in the Keychain, set the project forge"]
  N13["Initialize a product or a prototype"]
  N14(["Workspace ready: the inbox opens"]):::done
  N1 --> N2
  N2 --> N3
  N3 -- "yes" --> N5
  N3 -- "no" --> N4
  N4 --> N3
  N5 -- "yes" --> N8
  N5 -- "no" --> N6
  N6 --> N7
  N7 --> N8
  N8 -- "yes" --> N9
  N8 -- "no" --> N13
  N9 -- "yes" --> N11
  N9 -- "no" --> N10
  N10 --> N11
  N11 -- "yes" --> N14
  N11 -- "no" --> N12
  N12 --> N14
  N13 --> N9
  classDef gate fill:#1d1d1f,color:#fff,stroke:#1d1d1f
  classDef agent fill:#fff3d6,stroke:#f0c46b,color:#7a4b00
  classDef done fill:#ddf3e4,stroke:#1a7f37,color:#1a7f37
```

**Sequence.** _To draw, if the task crosses the app boundary._

**Notes.** The first-launch path: tools, workspace, projects, plugins, forge. Each decision has a fix with the person's consent, so the path always ends in a working workspace or in a known list of what is unavailable.

## Screens and dialogs

### DLG-SET-01 New workspace { #dlg-set-01 }

**Kind:** Sheet · **Use cases:** [UC-SET-02](#uc-set-02) · **Status:** draft

**Purpose.** The smallest sheet of the area: a name and, optionally, the folder that holds the projects.

**Mockup.**

```mockitdown
import SwiftUI
@Screen(title: "New workspace", id: "DLG-SET-01", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 12) {
  Text("New workspace").font(.title3)
  Form {
    TextField("Name", text: "CallSheet").id("E1").callout(1, alignment: .topTrailing)
    LabeledContent("Projects folder") {
      HStack { Text("~/Projects/CallSheet").font(.callout); Spacer(); Button("Choose…") }
    }.id("E2").callout(2, alignment: .topTrailing)
  }
  Text("4 projects found below this folder. They are listed for you to choose next.").font(.caption).foregroundStyle(.secondary).id("E3").callout(3, alignment: .topTrailing)
  HStack { Spacer(); Button("Cancel"); Button("Create").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .top) }
}
.padding(16)
.frame(width: 520)
```

**States.**

- state name taken: the name exists → Create is disabled and the field says so

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Name | free text | required and unique among workspaces |
| Projects folder | a folder chosen with the system panel | optional |
| Found count | a scan of the chosen folder for `.specitout/sdd.json` | informational; the list itself is chosen next (DLG-SET-02) |
| Create | name and folder | creates the workspace and, if a folder was chosen, opens Add projects |

</div>

**Entry and exit.**

- entry: New workspace in the Workspace manager; File > New Workspace (⌥⌘N); Return creates, Esc cancels

### DLG-SET-02 Add projects { #dlg-set-02 }

**Kind:** Sheet · **Use cases:** [UC-SET-03](#uc-set-03) · **Status:** draft

**Purpose.** Shows what a scan found so the person chooses, not the app. Plugin state is part of each row because it decides whether the project can be worked on once added.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Add projects", id: "DLG-SET-02", device: .fit, chrome: "none")

struct FoundRow: View {
  var name: String
  var kind: String
  var plugin: String
  var pin: String = ""
  var tint: String = "#2f9e44"
  var on: Bool = true
  var body: some View {
    HStack(spacing: 8) {
      Checkbox("", isOn: on).frame(width: 24)
      Text(name).font(.callout).frame(width: 190, alignment: .leading)
      Text(kind).font(.caption).frame(width: 120, alignment: .leading)
      Pill(text: plugin, tint: tint)
      Spacer()
      Text(pin).font(.caption).foregroundStyle(.secondary)
    }
    .padding(.vertical, 3)
  }
}

VStack(alignment: .leading, spacing: 10) {
  Text("Add projects").font(.title3)
  HStack { Text("~/Projects").font(.callout); Spacer(); Button("Choose another folder…"); Button("Rescan", systemImage: "arrow.clockwise") }.id("E1").callout(1, alignment: .topTrailing)
  Text("Found 5 repositories with .specitout/sdd.json").font(.caption).foregroundStyle(.secondary)
  List {
    FoundRow(name: "CallSheet-Definition", kind: "definition", plugin: "specitout ok")
    FoundRow(name: "CallSheet-Spec", kind: "specification", plugin: "specitout ok", pin: "pin: Definition 0.4.0")
    FoundRow(name: "CallSheet-macOS", kind: "implementation", plugin: "specitout ok", pin: "pin: Spec 1.2.0")
    FoundRow(name: "ShotList-Prototype", kind: "prototype", plugin: "vibeitout ok")
    FoundRow(name: "RunOfShow-Prototype", kind: "prototype", plugin: "wrong plugin", tint: "#e03131", pin: "enables specitout")
  }
  .id("E2").callout(2, alignment: .topTrailing)
  .ref("F-SET-2.AC2")
  HStack {
    Text("1 project needs its plugin fixed.").font(.caption).foregroundStyle("#e03131")
    Button("Fix…").id("E3").callout(3, alignment: .top)
    Spacer()
    Button("Cancel"); Button("Add 5 projects").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .top)
  }
}
.padding(16)
.frame(width: 700)
```

**States.**

- state empty: nothing found → 'No SpecItOut projects below this folder' with Choose another folder… and Initialize…
- state scanning: the scan runs → rows appear as found

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Folder | the folder to scan, four levels deep | Choose another folder… and Rescan; dropping a folder onto the sheet scans it |
| Scan result | every repository with `.specitout/sdd.json` | a table: tick box, name, kind, plugin state, pin; unreadable manifests are listed with the reason and cannot be ticked; repositories already in the workspace are ticked and disabled |
| Fix… | the selected rows that carry a plugin flag | opens Enable plugin for project (DLG-SET-03) |
| Add | the ticked rows | adds them to the workspace and closes the sheet |

</div>

**Entry and exit.**

- entry: Add projects in the Workspace manager, after New workspace, or a folder dropped on the sidebar

### DLG-SET-03 Enable plugin for project { #dlg-set-03 }

**Kind:** Sheet · **Use cases:** [UC-SET-03](#uc-set-03), [UC-SET-09](#uc-set-09) · **Status:** draft

**Purpose.** The consent sheet for changing plugin settings. It shows the exact diff and says when the change takes effect; nothing is written before the person agrees.

**Mockup.**

```mockitdown
import SwiftUI
@Screen(title: "Enable plugin for project", id: "DLG-SET-03", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  Text("Enable the right plugin for RunOfShow-Prototype").font(.title3)
  VStack(alignment: .leading, spacing: 3) {
    Text("This project is a prototype (kind: prototype), so it must use vibeitout@specitout-plugins and not specitout@specitout-plugins.").font(.callout)
    Text("Today it enables: specitout@specitout-plugins.").font(.caption).foregroundStyle(.secondary)
  }
  .id("E1").callout(1, alignment: .topTrailing)
  Text("Change to .claude/settings.json").font(.headline)
  CodeBlock("  \"enabledPlugins\": {\n-   \"specitout@specitout-plugins\": true\n+   \"vibeitout@specitout-plugins\": true\n  }").id("E2").callout(2, alignment: .topTrailing).ref("F-SET-2.AC5")
  Text("Takes effect in a new agent session. Sessions already running keep their plugin.").font(.caption).foregroundStyle(.secondary).id("E3").callout(3, alignment: .topTrailing)
  Checkbox("I agree to this change", isOn: true).id("E4").callout(4, alignment: .topTrailing)
  HStack { Spacer(); Button("Cancel"); Button("Apply").buttonStyle(.borderedProminent).id("E5").callout(5, alignment: .top) }
}
.padding(16)
.frame(width: 560)
```

**States.**

- state mixed kind: `kind` mixes prototype with another kind → no change is offered; the sheet explains why
- state write failed: the file cannot be written → the error with Show file (DLG-CMN-04)

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Finding | the project's `kind` and its `enabledPlugins` | names the plugin required and what is enabled now |
| Change | the exact diff to `.claude/settings.json`, and to `~/.claude/settings.json` when a plugin is enabled at user level | read-only; the user-level part has its own tick box |
| Effect note | the project's running sessions | says the change takes effect in a new session; running sessions are listed |
| Agreement | a tick box | Apply stays disabled until it is ticked |
| Apply | the diff | writes the file(s); declining leaves them untouched |

</div>

**Entry and exit.**

- entry: the Fix plugin button in the Workspace manager, Add projects or the sidebar; Esc cancels

### SCR-SET-01 Welcome and setup checklist { #scr-set-01 }

**Kind:** Window · **Use cases:** [UC-SET-01](#uc-set-01) · **Status:** draft

**Purpose.** A window of its own that opens before any workspace, because nothing else works until the tools are in place. Each prerequisite is one row; the fix for a row is shown as the exact command and runs only when the person clicks Run.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Welcome and setup checklist", id: "SCR-SET-01", device: .fit, chrome: "macos")

struct PrereqRow: View {
  var name: String
  var detail: String
  var state: String
  var tint: String = "#2f9e44"
  var fix: String = ""
  var body: some View {
    HStack(spacing: 10) {
      Circle().fill(tint).frame(width: 10, height: 10)
      VStack(alignment: .leading, spacing: 1) {
        Text(name).font(.callout)
        Text(detail).font(.caption).foregroundStyle(.secondary)
      }
      Spacer()
      Pill(text: state, tint: tint)
      if fix != "" { Button(fix) }
    }
    .padding(.vertical, 4)
  }
}

VStack(alignment: .leading, spacing: 12) {
  HStack(spacing: 10) {
    Icon("shippingbox").font(.largeTitle)
    VStack(alignment: .leading, spacing: 2) {
      Text("Welcome to SpecItOut").font(.title2)
      Text("The suite needs these tools on this Mac. Fix what is missing, then continue.").font(.callout).foregroundStyle(.secondary)
    }
  }
  List {
    PrereqRow(name: "git 2.45", detail: "Repositories, branches and worktrees", state: "ok")
    PrereqRow(name: "Claude Code 2.4", detail: "The agent CLI that runs agent sessions", state: "ok")
    PrereqRow(name: "python 3.12", detail: "The plugin clients run on it", state: "ok")
    PrereqRow(name: "SpecItOut plugin 1.39", detail: "sio, sio-docs, sio-cost, sio-delegate, sio-policy", state: "ok")
    PrereqRow(name: "SIO-Vault plugin", detail: "sio-vault: the knowledge vault", state: "missing", tint: "#e03131", fix: "Fix…")
    PrereqRow(name: "VibeItOut plugin 0.8", detail: "vio, vio-docs: prototypes", state: "outdated", tint: "#f08c00", fix: "Fix…")
    PrereqRow(name: "Vault", detail: "~/.claude/specitout.json names no vault", state: "not set", tint: "#f08c00", fix: "Fix…")
    PrereqRow(name: "Plugin scope", detail: "No plugin is enabled at user level", state: "ok")
  }
  .id("E1").callout(1, alignment: .topTrailing)
  .ref("F-SET-1.AC1")
  VStack(alignment: .leading, spacing: 4) {
    Text("Fix SIO-Vault plugin").font(.headline)
    CodeBlock("claude plugin install sio-vault@specitout-plugins")
    HStack { Text("Runs on this Mac, in ~/.specitout. Nothing runs until you click Run.").font(.caption).foregroundStyle(.secondary); Spacer(); Button("Cancel"); Button("Run").buttonStyle(.borderedProminent) }
  }
  .padding(8).border(.separator).cornerRadius(6)
  .id("E2").callout(2, alignment: .topTrailing)
  .ref("F-SET-1.AC2")
  HStack {
    Button("Check again", systemImage: "arrow.clockwise").id("E3").callout(3, alignment: .top)
    Text("5 of 8 ok · vault functions are unavailable until the vault is set").font(.caption).foregroundStyle(.secondary)
    Spacer()
    Button("Continue").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .top)
  }
}
.padding(16)
.frame(width: 720)
```

**States.**

- state checking: checks are running → rows show a spinner; the buttons wait
- state fix running: a command is running → the row shows its output and Cancel; other Fix buttons are disabled
- state failed: a command failed → the row stays red with the failing command, its output, Retry and Show log (PAT-5, DLG-CMN-04)
- state all ok: every row is ok → the window says 'The suite is ready' and Continue is the default button

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Prerequisite list | git, agent CLI, python, SpecItOut, SIO-Vault and VibeItOut plugins, the vault, plugin scope; state, version and purpose from the version commands and `sio env` | one row each with a state pill (ok, outdated, missing, not set); a row that is not ok has a Fix… button; rows can be expanded to show the command that checked them |
| Fix panel | the exact command or settings change that fixes the selected row | shows where it runs; Run executes it and streams the output; Cancel closes the panel; nothing runs before Run |
| Check again | all checks | repeats every check; also runs on its own after each fix |
| Continue | the workspace step | enabled when no required row is open; names what is unavailable when rows are left open |

</div>

**Entry and exit.**

- entry: first launch of any app of the suite when no workspace exists; Help > Setup checklist later; the window is its own window, not part of a workspace
- Return presses the default button; Esc closes the window if every required row is ok, otherwise asks first
- Continue opens the Workspace manager with New workspace open (SCR-SET-02, DLG-SET-01)

### SCR-SET-02 Workspace manager { #scr-set-02 }

**Kind:** Window · **Use cases:** [UC-SET-02](#uc-set-02), [UC-SET-10](#uc-set-10) · **Status:** draft

**Purpose.** Lists the workspaces of this person and the projects of the selected one. It is where a project is added, removed or found to carry the wrong plugin. Every app of the suite reads the same list.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Workspace manager", id: "SCR-SET-02", device: .fit, chrome: "macos")

struct ProjRow: View {
  var name: String
  var kind: String
  var tint: String = "#1c7ed6"
  var plugin: String = "specitout ✓"
  var flag: String = ""
  var body: some View {
    HStack(spacing: 8) {
      Label(name, systemImage: kind == "prototype" ? "bolt.horizontal" : "folder")
      Spacer()
      Pill(text: kind, tint: tint)
      Text(plugin).font(.caption).foregroundStyle(.secondary).frame(width: 110)
      if flag != "" { Button(flag).foregroundStyle("#e03131") } else { Text("").frame(width: 90) }
    }
    .padding(.vertical, 3)
  }
}

HStack(alignment: .top, spacing: 0) {
  VStack(alignment: .leading, spacing: 8) {
    Text("Workspaces").font(.headline)
    List(selection: "CallSheet") {
      Label("CallSheet", systemImage: "square.stack").badge(5)
      Label("Side projects", systemImage: "square.stack").badge(2)
    }
    .id("E1").callout(1, alignment: .topTrailing)
    .ref("F-SET-2.AC1")
    HStack { Button("New workspace…", systemImage: "plus").id("E3").callout(3, alignment: .top); Spacer(); Button("Close") }
  }
  .padding(12).frame(width: 240)
  Divider()
  VStack(alignment: .leading, spacing: 8) {
    HStack {
      Text("CallSheet").font(.title3)
      Text("~/Projects/CallSheet · opened by SpecItOut, BuildItOut, MockItOut").font(.caption).foregroundStyle(.secondary)
      Spacer()
      Button("Add projects…", systemImage: "folder.badge.plus").id("E4").callout(4, alignment: .top)
      Button("Initialize…", systemImage: "wand.and.stars")
    }
    List {
      ProjRow(name: "CallSheet-Definition", kind: "definition")
      ProjRow(name: "CallSheet-Spec", kind: "specification")
      ProjRow(name: "CallSheet-macOS", kind: "implementation", tint: "#0c8599").selected()
      ProjRow(name: "ShotList-Prototype", kind: "prototype", tint: "#7048e8", plugin: "vibeitout ✓")
      ProjRow(name: "RunOfShow-Prototype", kind: "prototype", tint: "#7048e8", plugin: "specitout ✗", flag: "Fix plugin…")
    }
    .id("E2").callout(2, alignment: .topTrailing)
    .ref("F-SET-2.AC4")
    HStack {
      Text("CallSheet-macOS · pin: CallSheet-Spec 1.2.0 · forge: github ana-films/CallSheet-macOS").font(.caption).foregroundStyle(.secondary)
      Spacer()
      Button("Project settings…")
      Button("Remove from workspace").id("E5").callout(5, alignment: .top)
    }
  }
  .padding(12).frame(width: 640)
}
.frame(width: 900)
```

**States.**

- state empty: no workspace → 'No workspace yet' with New workspace and Add projects
- state flagged: a project has a plugin flag → its row shows the flag and the sidebar shows a badge on the project
- state missing folder: a project's folder no longer exists → the row is dimmed with 'Folder not found' and Locate… and Remove

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Workspace list | the suite's shared workspace store | one row per workspace with its project count; selecting one shows its projects; the same list is shown by every app |
| Project list | the projects of the selected workspace, each read from `sdd.json` | a row shows name, a kind pill (definition, design, specification, implementation, prototype), the plugin state and, when flagged, a red Fix plugin… button that opens the enable sheet (DLG-SET-03) |
| New workspace | the name and folder | opens the New workspace sheet (DLG-SET-01) |
| Add projects and Initialize | a folder, or the wizard | Add projects opens DLG-SET-02; Initialize opens the wizard (SCR-INIT-01) |
| Remove from workspace | the selected project | asks for confirmation (DLG-CMN-03); the repository is not touched |

</div>

**Entry and exit.**

- entry: Window > Workspace manager (⌥⌘W) and File > Manage Workspaces; opens after the setup checklist
- double-click a project opens it in the app that owns its kind (APP-7); Project settings… opens the sheet (SCR-SET-04)

### SCR-SET-03 Settings { #scr-set-03 }

**Kind:** Window · **Use cases:** [UC-SET-05](#uc-set-05), [UC-SET-07](#uc-set-07), [UC-SET-08](#uc-set-08), [UC-SET-11](#uc-set-11), [UC-SET-15](#uc-set-15) · **Status:** draft

**Purpose.** The settings window of the whole suite. The Agents and models tab is drawn: hosts, the folder in which each project's sessions start and whether the agent CLI trusts it, models per agent, and delegation. The other tabs follow the same row pattern.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Settings — Agents and models", id: "SCR-SET-03", device: .fit, chrome: "macos")

VStack(alignment: .leading, spacing: 12) {
  Picker("Tab", selection: "Agents and models") {
    Text("General"); Text("Accounts and forges"); Text("Agents and models"); Text("Notifications"); Text("Terminal"); Text("Pricing")
  }.pickerStyle(.segmented).id("E1").callout(1, alignment: .topTrailing)
  Text("Agent hosts").font(.headline)
  List {
    HStack { Text("Claude Code 2.4").frame(width: 180, alignment: .leading); Text("claude").font(.caption).monospaced().frame(width: 120, alignment: .leading); Pill(text: "default", tint: "#2f9e44"); Spacer(); Text("3 projects").font(.caption).foregroundStyle(.secondary) }
    HStack { Text("Qwen Code 0.9").frame(width: 180, alignment: .leading); Text("qwen").font(.caption).monospaced().frame(width: 120, alignment: .leading); Spacer(); Text("0 projects").font(.caption).foregroundStyle(.secondary) }
    HStack { Text("OpenCode").frame(width: 180, alignment: .leading); Text("not found").font(.caption).foregroundStyle("#e03131"); Spacer(); Button("How to install") }
  }
  .id("E2").callout(2, alignment: .topTrailing)
  Text("Project host and start folder").font(.headline)
  Form {
    LabeledContent("CallSheet-macOS") { HStack { Picker("Host", selection: "Claude Code") { Text("Claude Code") }.labelsHidden(); Text("starts in ~/Projects/CallSheet/CallSheet-macOS").font(.caption).foregroundStyle(.secondary); Pill(text: "trusted", tint: "#2f9e44") } }
    LabeledContent("ShotList-Prototype") { HStack { Picker("Host", selection: "Claude Code") { Text("Claude Code") }.labelsHidden(); Text("starts in ~/Projects/ShotList-Prototype").font(.caption).foregroundStyle(.secondary); Pill(text: "waiting for you", tint: "#f08c00") } }
  }
  .id("E3").callout(3, alignment: .topTrailing).ref("F-SET-5.AC2")
  Text("Models and delegation").font(.headline)
  List {
    HStack { Text("implementer").frame(width: 160, alignment: .leading); Picker("Model", selection: "sonnet") { Text("sonnet") }.labelsHidden(); Spacer(); Toggle("Delegated", isOn: false) }
    HStack { Text("issue-reviewer").frame(width: 160, alignment: .leading); Picker("Model", selection: "opus") { Text("opus") }.labelsHidden(); Spacer(); Toggle("Delegated", isOn: true) }
    HStack { Text("vault-scribe").frame(width: 160, alignment: .leading); Picker("Model", selection: "haiku") { Text("haiku") }.labelsHidden(); Spacer(); Toggle("Delegated", isOn: true) }
  }
  .id("E4").callout(4, alignment: .topTrailing).ref("F-SET-5.AC3")
  HStack { Text("Sessions never start in your home folder.").font(.caption).foregroundStyle(.secondary); Spacer(); Button("Revert"); Button("Apply").buttonStyle(.borderedProminent).id("E5").callout(5, alignment: .top) }
}
.padding(16)
.frame(width: 960)
```

**States.**

- state host missing: no agent CLI → the tab shows how to install one and links to the setup checklist (SCR-SET-01)
- state trust wait: a project folder is not trusted yet → the project row shows 'waiting for you' and Show terminal
- state unsaved: a row was changed → Apply is enabled and the tab title shows a dot

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Tabs | General, Accounts and forges, Agents and models, Notifications, Terminal, Pricing | one pane per tab; Process policy and Organization are panes reached from General (SCR-SET-05, SCR-SET-06) |
| Agent hosts | the agent CLIs found on this Mac with versions | one row each with the command, the default marker and the number of projects using it; a missing host shows How to install |
| Project host and start folder | each project of the workspace | a host picker, the folder in which sessions start (always the project folder or `~/.specitout`, never the home folder) and a trust state; 'waiting for you' means the agent CLI is showing its trust prompt in the terminal and the app sends nothing (UXR-SET-002) |
| Models and delegation | `sio config show` and `sio-delegate list` | a model picker per agent and a Delegated toggle per function; the model list is what the host offers |
| Apply | the changed rows | writes the changes through `sio config` and `sio-delegate`; Revert discards them; General, Notifications and Terminal apply at once |

</div>

**Entry and exit.**

- entry: ⌘, in any app; the Settings window is shared by the suite and opens on the last tab used
- the Accounts and forges tab lists accounts (host, alias, 'Keychain') with Add account, Verify, Replace token and the projects each serves; the token field is secure and never shown again (UC-SET-05)
- the Pricing tab lists models with USD per million tokens for input and output (UC-SET-15)

### SCR-SET-04 Project settings: roles, identities, pins { #scr-set-04 }

**Kind:** Sheet · **Use cases:** [UC-SET-06](#uc-set-06), [UC-SET-12](#uc-set-12), [UC-SET-14](#uc-set-14), [UC-INIT-06](initialize.md#uc-init-06) · **Status:** draft

**Purpose.** A sheet over the Workspace manager for one project: who holds which role by handle, which upstream version the project pins to and what moving the pin would change, and the audience of its documentation site. The change to `sdd.json` is always shown before it is saved.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Project settings: roles, identities, pins", id: "SCR-SET-04", device: .fit, chrome: "none")

struct RoleRow: View {
  var role: String
  var handles: [String]
  var body: some View {
    HStack(spacing: 8) {
      Text(role).font(.callout).frame(width: 140, alignment: .leading)
      ForEach(handles) { h in Chip(h) }
      Spacer()
      Button("Add", systemImage: "plus")
    }
    .padding(.vertical, 2)
  }
}

VStack(alignment: .leading, spacing: 10) {
  HStack { Text("CallSheet-macOS").font(.title3); Pill(text: "implementation", tint: "#0c8599"); Spacer(); Text("acting as ana: Developer").font(.caption).foregroundStyle(.secondary) }
  Text("Roles").font(.headline)
  List {
    RoleRow(role: "Product Owner", handles: ["ana"])
    RoleRow(role: "Architect", handles: ["cleo"])
    RoleRow(role: "Developer", handles: ["ana", "ben"])
    RoleRow(role: "Reviewer", handles: ["ben"])
    RoleRow(role: "QA", handles: ["dee"])
  }
  .id("E1").callout(1, alignment: .topTrailing).ref("F-SET-4.AC1")
  Text("Handles are aliases. Real names and emails stay in the organization's private data.").font(.caption).foregroundStyle(.secondary)
  Text("Pins").font(.headline)
  List {
    HStack { Text("Specification").frame(width: 140, alignment: .leading); IDChip(id: "CallSheet-Spec"); Text("pinned 1.2.0").font(.caption); Pill(text: "1.3.0 available", tint: "#f08c00"); Spacer(); Button("Move pin…") }
  }
  .id("E2").callout(2, alignment: .topTrailing).ref("F-INIT-2.AC3")
  Text("Moving to 1.3.0 changes 4 items; 6 of this project's items would become suspect.").font(.caption).id("E3").callout(3, alignment: .topTrailing).ref("F-INIT-2.AC4")
  Text("Documentation site").font(.headline)
  HStack { Picker("Audience", selection: "internal") { Text("internal") }; Text("public is refused: the repository is private").font(.caption).foregroundStyle(.secondary) }.id("E4").callout(4, alignment: .topTrailing)
  Text("Change to .specitout/sdd.json").font(.headline)
  CodeBlock("  \"roles\": {\n    \"developer\": [\"ana\", \"ben\"],\n+   \"qa\": [\"dee\"]\n  }").id("E5").callout(5, alignment: .topTrailing).ref("F-SET-4.AC3")
  HStack { Spacer(); Button("Cancel"); Button("Save and commit").buttonStyle(.borderedProminent).id("E6").callout(6, alignment: .top) }
}
.padding(16)
.frame(width: 640)
```

**States.**

- state unchanged: nothing edited → Save is disabled
- state backwards pin: the chosen version is older than the pin → the effect line warns and Move pin asks to confirm
- state dirty tree: the project has uncommitted changes → Save explains and does not write

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Roles | `roles` of the project's `sdd.json` | a row per role with handle chips; Add chooses from the organization's aliases; a chip's remove button removes the handle |
| Pins | `upstream` pins of the project and the latest released version of each upstream tier | pinned version, latest version and Move pin…; the version list is the upstream's released versions |
| Pin effect | the change between the two versions and the suspect count | shown when a version is chosen; Move pin is disabled while it computes |
| Documentation audience | `docs` audience of the project | public, internal or public-site; public is refused for a private repository with the reason |
| Change preview | the diff of `sdd.json` | read-only; updates as the controls change; this is what Save writes |
| Save and commit | the diff | writes `sdd.json` and commits with the acting alias; Cancel discards |

</div>

**Entry and exit.**

- entry: Project settings… in the Workspace manager (SCR-SET-02) or from the project's context menu (⌥⌘,); a pin badge in the sidebar opens it on Pins
- signed decisions (UC-SET-12) add a Signing section here later

### SCR-SET-05 Settings: process policy { #scr-set-05 }

**Kind:** Pane · **Use cases:** [UC-SET-11](#uc-set-11) · **Status:** stub

**Purpose.** Placeholder for the process policy pane: one row per gate with required or automatic and the preset. To be designed with UC-SET-11.

**Mockup.** _To draw._

**States.** _Empty · loading · populated · error · read-only._

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Gate table | each gate with its required or automatic setting and the preset | to be designed in the BuildItOut and SpecItOut round |

</div>

**Entry and exit.**

- entry: Settings > General > Process policy (UC-SET-11)

### SCR-SET-06 Settings: organization { #scr-set-06 }

**Kind:** Pane · **Use cases:** [UC-SET-13](#uc-set-13) · **Status:** stub

**Purpose.** Placeholder for the organization pane that keeps people by alias. To be designed with UC-SET-13.

**Mockup.** _To draw._

**States.** _Empty · loading · populated · error · read-only._

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| People table | alias, global roles, per-project overrides, token references; no real names are shown in repositories | to be designed (UC-SET-13) |

</div>

**Entry and exit.**

- entry: Settings > General > Organization

## UX requirements

### UXR-SET-001 Tokens only in the Keychain { #uxr-set-001 }

A leaked token outlives the project. The Keychain is the only place for it.

| | Statement |
|---|---|
| C1 | A forge or agent token MUST be stored only in the macOS Keychain and be referred to everywhere else by a name (`keychain:<account>`). |
| C2 | A token MUST NOT appear in a repository file, a settings file, a log, a command line, an environment of a visible process, a crash report or an annotation; entry fields for it MUST be secure fields that never show the value again. |
| C3 | A command that needs a token MUST receive it through the Keychain reference or a short-lived environment of the child process only. |
| V1 | After saving a token, search the repositories of the workspace, `~/.claude/specitout.json`, the app's logs and `ps` output for the token text; it MUST not be found. |
| V2 | Revoke the token on the forge; the app MUST report the failing account and command and MUST NOT fall back silently. |

### UXR-SET-002 Agent sessions never start in the home folder { #uxr-set-002 }

A session in the home folder opens on the trust prompt and triggers privacy prompts; text typed into a trust prompt answers it. Both are avoided by rule.

| | Statement |
|---|---|
| C1 | The app MUST start an agent session in the folder the work is about (the project or repository); otherwise in `~/.specitout`; otherwise in `/tmp`. It MUST NOT start one in `$HOME` or in `~/Documents` itself. |
| C2 | Before it sends any prompt to a session, the app MUST check that the working directory or a folder above it has `hasTrustDialogAccepted` in `~/.claude.json` (read only). If not, it MUST show that the agent is waiting for the person to answer in the terminal, and hold the prompt until they have. |
| C3 | The app MUST NOT type into a trust or permission prompt; permission prompts stay visible in the terminal pane for the person to answer. |
| V1 | Start a session in a never-trusted project folder; the app shows 'waiting for you' and sends nothing until the trust prompt is answered by hand. |
| V2 | Start a session with no project open; the process's working directory is `~/.specitout`. |
