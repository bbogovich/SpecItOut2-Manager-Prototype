# SpecItOut (prototype)

The SpecItOut management app: the lifecycle dashboard, issues and the work queue, the documentation sites, embedded agent terminals and the vault monitor.

## Stage

Prototype, native Swift (SwiftUI, macOS first). Cross-platform prototypes are a later stage and
will live in their own repositories.

## Relationship to the plugins

The plugins (SpecItOut, VibeItOut, VaultItOut) are complete without this app: every lifecycle step runs
from an agent session through the plugin's commands. The app adds convenience over the same files and
clients (`sio`, `sio-vault`, `sio-docs`) — it never writes issue or vault files behind their backs.

## Dependencies

Platform frameworks only by default. Any third-party package must be justified (complexity, stability,
transitive tree, how much is used, licence — never GPL) in this README before it is added.

## Code carried over from the original SpecItOut app

Much of the original app (`../../../SpecItOut/app/SpecItOut/SpecItOut`, now frozen) is reused here. Carry it
over file by file, adapting each to the plugin's clients rather than the old `vg`/`sio` paths:

| Area | Original sources | Plan |
|---|---|---|
| Vault monitor | `Core/VaultGraphClient.swift`, `VaultCLI.swift`, `VaultNote.swift`, `VaultNoteEditing.swift`, `VaultStatistics.swift`, `VaultLogReader.swift`, `VaultLogAnalysis.swift`, `VaultMaintenance.swift`, `GraphLayout.swift`, `GraphDiagramModel.swift`, `VaultModel.swift`; `Views/Vault*View.swift`, `GraphDiagramView.swift` | Works very well: copy nearly verbatim, with light cleanup, and point it at the plugin's `sio-vault` (resolved from `~/.claude/specitout.json` and the installed VaultItOut plugin) instead of `vg` |
| Work queue | `Core/WorkQueue.swift`; `Views/WorkQueueModeView.swift`, `IssueQueueView.swift` | Reuse, adapted to the 2.0 queue (`sio issues queue …`) and the new lifecycle stages |
| Terminal | `Core/TerminalSession.swift`, `TerminalActivity.swift`; `Views/TerminalPanel.swift`, `TerminalHostView.swift` | Reuse (SwiftTerm, MIT — the one justified dependency carried over) |
