---
id: UC-DOC-01
title: Read a documentation site in the app
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DOC
persona: [all]
serves: [F-DOC-1]
realizes: [F-DOC-1.UC-1]
satisfies: [F-DOC-1.AC1, F-DOC-1.AC2, F-DOC-1.AC3, F-DOC-1.AC4]
screens: [SCR-DOC-01, DLG-CMN-04]
source: [SRC-2#UC-NAV-07, SRC-10#overlay, SRC-8#docs]
hash: 844250e8a729
pins: [definition@0.2.0]
---

G1: Read any tier's documentation site of a project, at the current version or a version I pin, without changing the repository.
P1: A project with at least one tier that has a documentation site is in the workspace.
T1: The person opens Docs in the sidebar (⌘D), follows a doc link from an ID chip, or opens a tier's version from the sidebar.
S1: The viewer shows the site of the last tier read, with a tier picker (definition, design, specification, implementation) and a version picker: Current, or a released version (SCR-DOC-01).
S2: The first time, the app builds the site into its own folder with the project's docs client and shows progress; later, it reuses the build until the source changes.
S3: The person reads, follows links and uses the site's search; links outside the site open in the system browser.
S4: The person picks an earlier version; the site is built at that version from the tier's history and shown with a "Pinned: 0.3.1" banner.
S5: The person edits a source file elsewhere; the page the person is reading refreshes within thirty seconds and keeps the scroll position.
X1: S2 — the build fails → the viewer shows the client's own error with Show log and Retry; the last good build stays readable (DLG-CMN-04).
X2: S2 — the site tool (MkDocs and its theme) is not installed → the viewer names the package and the project's `requirements.txt`, and offers to create the app's environment from it.
X3: S4 — the version does not exist → the picker lists only released versions; "Unreleased changes" is a separate entry for the current tree.
O1: The built site is in the app's folder (`~/Library/Application Support/<app>/docs/<project>/<tier>/<version>/`); the repository is untouched.
K1: None.
W1: `sio-docs build` or `vio-docs build` (current tree, writes `docs/` of the docs worktree; the app does this elsewhere); `sio-docs build --tier definition --at 0.3.1 --out <dir>`; `mkdocs serve -f mkdocs.yml`.
