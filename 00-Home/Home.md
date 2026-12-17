---
title: Home
type: moc
module: 00-home
status: under-review
owner: Gianlucca Arbocco
version: 0.1
last_reviewed: 2026-12-14
next_review: 2027-03-14
language: [en]
applies_to: [all-pms]
tags: [home, dashboard]
---
# Central PM Brain

The Central PM Brain defines **how** the LATAM PM department works. Client Brains define **what** we know about each operation. Skills turn the standards into consistent execution.

> Status: **Phase 1 (V1 Standardization)**. Every note is `under-review` until approved by its Knowledge Owner. Nothing here is an official standard yet.

## Start here
- [[How-to-use]] — how to find, use and propose changes
- [[Knowledge-Index]] — compact list of every note (Skills read this first)
- [[std-metadata-and-naming]] — how notes are named and tagged
- [[std-governance]] — who approves what

## Modules
| # | Module | Map | Owner (proposed) |
|---|---|---|---|
| 01 | Governance & Operating Model | [[moc-governance]] | Justin Herten-Greaven |
| 02 | Communication Standards | [[moc-communication]] | Gianlucca Arbocco |
| 03 | Presentation & Documentation | [[moc-presentations]] | Jazmin Badillo |
| 04 | Meetings & Follow-up | [[moc-meetings]] | Jazmin Badillo |
| 05 | ClickUp & Case Management | [[moc-clickup]] | Gianlucca Arbocco |
| 06 | Operational Processes & SOPs | [[moc-processes]] | Justin Herten-Greaven |
| 07 | Reporting & Business Performance | [[moc-reporting]] | Justin Herten-Greaven |

Also: [[moc-templates]] · [[moc-skills]] · [[moc-references]] · [[moc-contributions]] · [[CHANGELOG]]

## Roadmap
| Level | Goal | Status |
|---|---|---|
| V1 Standardization | Everyone works to the same approved standards | In progress |
| V2 AI Assistance | Claude drafts and analyzes with 6 MVP Skills; PM approves | Not started |
| V3 Operational Automation | Claude executes authorized actions in ClickUp, Gmail, Google Workspace | Not started |

## Due for review
```dataview
TABLE owner, status, next_review
WHERE next_review AND date(next_review) <= date(today)
SORT next_review ASC
```
*(The table above needs the Dataview community plugin; without it, use [[Knowledge-Index]].)*
