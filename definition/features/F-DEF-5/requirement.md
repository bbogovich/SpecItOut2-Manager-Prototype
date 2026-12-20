---
id: F-DEF-5
title: Ingest sources, run research spikes and maintain the definition's context
status: active
version: 0.2.0
rev: 0
page: FEAT.DEF
slot: features
order: 5
source: [SRC-2#UC-DEF-02, SRC-2#UC-DEF-08, SRC-2#UC-DEF-17, SRC-2#UC-DEF-18, SRC-2#UC-DEF-20, SRC-2#UC-DEF-21, SRC-2#UC-DEF-22]
requires: [F-DEF-1]
hash: f12bc737beda
---

G1: A product owner turns stakeholder documents and research questions into traced, proposed definition items, and keeps the definition's personas and overview current (V2).
C1: Source documents are ingested and each proposed feature or change request cites the passage it came from.
C2: A revised source is ingested again; the differences are shown and the items citing changed passages become suspect.
C3: A research spike asks one time-boxed question and produces a sourced page and, when it settles a decision, a decision record.
C4: Personas, the overview pages and the glossary are edited with a revision row and approved by the owner.
C5: The owner declares the definition stable at 1.0.0 when its stability conditions hold (Later).
C6: A stakeholder document can be started from a base template so ingest maps it one to one (Later).
AC1: Every item proposed from a source names the source and the passage (UC-1).
AC2: Re-ingesting a revised source lists what changed and flags each item that cites a changed passage as suspect (UC-2).
AC3: A spike's page lists its sources and the question it answered (UC-3).
N1: The plugins have sdd-ingest, sdd-research, sio source add and sio source ingest; personas and overview editing are done by sdd-define today.
