---
id: F-INIT-3
title: Start a prototype and adopt a graduated one
status: active
version: 0.2.0
rev: 0
page: FEAT.INIT
slot: features
order: 3
source: [SRC-2#UC-INIT-07, SRC-4]
requires: [F-INIT-1]
hash: c5acdf45a9fa
---

G1: A person starts a new VibeItOut prototype from a one-paragraph description, hands it to the prototype app, and later can adopt a graduated prototype into SpecItOut projects.
C1: A new prototype takes a name, a folder, a kind, a language, a platform, a template and a description paragraph.
C2: The description paragraph is stored word for word as the first source of the prototype.
C3: The plan, with its repository, docs branch and issues branch, is shown as a dry run and applied only after agreement.
C4: A prototype's forge is chosen at creation: create a GitHub repository or stay local.
C5: After creation the prototype is added to the workspace and handed to the prototype app.
C6: Later: a graduated prototype's documents and history are turned into features and requirements of new SpecItOut projects; the prototype itself stays unchanged.
AC1: The first source of a new prototype holds the description paragraph exactly as typed (UC-1).
AC2: No repository exists until the person has confirmed the plan (UC-1).
AC3: After creation the prototype is in the workspace with the VibeItOut plugin enabled and no other (UC-1).
AC4: The prototype app opens on the new prototype; if it is not installed, the prototype shows read-only with the terminal command that does the work (UC-1).
AC5: Later: adopting a graduated prototype leaves the prototype's repositories byte-for-byte unchanged (UC-2).
A1: F-INIT-1
N1: The client is `vio init --name N --layout prototype --dir D [--impl-kind K] [--description T] [--design no] [--existing] [--apply]`.
N2: A prototype is never converted; graduation creates new SpecItOut repositories (the person's global instructions).
