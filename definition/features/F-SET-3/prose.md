**Problem.** Issues live on a branch and a forge, and the forge needs a token with enough scope. A token pasted into a file or a log is a leak that outlives the project.

**Change.** The token goes into the Keychain once, is checked before it is saved, and is referred to by name. Forge choices and issue migration are shown before they are applied.
