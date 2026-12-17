---
title: Knowledge governance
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
tags: [governance]
---
# Knowledge governance

Any PM can propose; only a module's Knowledge Owner can approve; only notes with `status: approved` are treated as standards by people or Skills.

## Roles
| Role | Who | Can do |
|---|---|---|
| PM Leadership | Justin Herten-Greaven, Director of Professional Services and Implementations | Sets priorities, approves governance and cross-module changes, resolves disputes |
| Vault Administrator | Gianlucca Arbocco | Merges approved pull requests, keeps [[Knowledge-Index]] and [[CHANGELOG]], archives deprecated notes |
| Knowledge Owners | See [[ref-knowledge-owners]] | Review and approve changes in their module, run review dates |
| PMs (contributors) | Gianlucca Arbocco, Jazmin Badillo | Use the Brain, propose changes, own their Communication Profile |

No one approves their own change alone: a change by a module's owner needs one review from another person in [[ref-knowledge-owners]].

## Lifecycle of a note
1. **draft** — work in progress, in `11-Contributions` or on a branch. Never used as a standard.
2. **under-review** — pull request open; the Knowledge Owner reviews within 10 working days.
3. **approved** — merged into its module, `version` raised, one line added to [[CHANGELOG]].
4. **deprecated** — moved to `12-Change-Log/deprecated` with `superseded_by`; kept for history, removed from [[Knowledge-Index]].

## How changes reach `main`
- `main` is protected on GitHub: every change goes through a pull request with 1 approval.
- The Vault Administrator may bypass this only for setup and typo fixes, and still logs them.

## Review cadence
| Type | Review every |
|---|---|
| Standards | 6 months |
| SOPs and templates | 12 months |
| PM profiles | Whenever the PM wants |

Notes past `next_review` appear on [[Home]].

## Change log
One line per approved change in [[CHANGELOG]]: date, note, version, what changed, approver.
