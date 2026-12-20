---
id: F-DOC-1
title: Read any tier's site without changing the repository
status: active
version: 0.2.0
rev: 0
page: FEAT.DOC
slot: features
order: 1
source: [SRC-2#UC-NAV-07, SRC-10#overlay, SRC-8#docs, SRC-9#docs-site]
hash: 34b02a241dfd
---

G1: A person reads the documentation site of any tier of a project, at the current or a pinned version, without anything in the project's repository changing.
C1: The definition, design, specification and implementation sites of a project can be read, each at the current version or a version the person pins.
C2: The site is built for reading into a place outside the repository; the repository's files, branches and working tree are untouched.
C3: A page stays current: when its source changes, the page the person reads is rebuilt.
C4: Every page maps back to the source file and line of each block it shows.
AC1: After reading any tier's site, `git status` of every project shows no new or changed file (UC-1).
AC2: A person can choose the current version or an earlier released version of a tier and read that one (UC-1).
AC3: A page's text changes within thirty seconds of its source file being saved (UC-1).
AC4: Links to other pages of the site stay inside the reader; links outside it open in the system browser (UC-1).
A1: F-SUITE-1
N1: The site is built by the project's own docs client (`sio-docs build` or `vio-docs build`); an overlay build keeps generated files out of the repository.
