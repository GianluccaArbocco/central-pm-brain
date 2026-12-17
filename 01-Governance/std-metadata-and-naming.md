---
title: Metadata and naming
type: standard
module: 01-governance
status: under-review
owner: Justin Herten-Greaven
reviewers: [Gianlucca Arbocco]
version: 0.1
last_reviewed: 2026-12-14
next_review: 2027-06-14
language: [en]
applies_to: [all-pms]
tags: [governance, metadata]
---
# Metadata and naming

## File names
Lowercase kebab-case with a type prefix. No dates or versions in names (they live in metadata), except proposals.

| Prefix | Type | Lives in | Example |
|---|---|---|---|
| `std-` | Standard: a rule to follow | 01 to 07 | `std-email-client-facing.md` |
| `sop-` | Step-by-step procedure | 06 | `sop-enterprise-implementation.md` |
| `tpl-` | Template to fill in | 08 | `tpl-meeting-minutes.md` |
| `ref-` | Reference material | 01, 10 | `ref-glossary.md` |
| `prop-` | Proposal or lesson | 11 | `prop-2026-12-weekly-report.md` |
| `moc-` | Map of Content | each module | `moc-communication.md` |
| `comm-profile-` | PM Communication Profile | 02/PM-Profiles | `comm-profile-jazmin-badillo.md` |

Exceptions: `Home`, `How-to-use`, `Knowledge-Index`, `CHANGELOG`, and `SKILL.md` inside each Skill folder.

## Folders
Numbered top-level folders (00 to 12), at most three levels deep. Skills live in `09-Skills/<skill-name>/SKILL.md` with an optional `resources/` folder.

## Metadata (YAML front matter)
Every note starts with:
```yaml
---
title: Client-facing email standard
type: standard          # standard | sop | template | reference | proposal | moc | skill | pm-profile
module: 02-communication
status: draft           # draft | under-review | approved | deprecated
owner: <First Last>
reviewers: [<First Last>]
version: 0.1
last_reviewed: YYYY-MM-DD
next_review: YYYY-MM-DD
language: [en]          # en, es
applies_to: [all-pms]   # or a role; never a client name
tags: []
supersedes:             # note this replaces, if any
superseded_by:          # set when deprecated
---
```

## Language
English first. Spanish is used for examples, client-facing templates and phrases where the client communicates in Spanish. Established technical terms (e.g. ticket, deploy, webhook) are not translated.

## Writing
Short sections, plain words, one idea per note. Link to other notes instead of copying them.
