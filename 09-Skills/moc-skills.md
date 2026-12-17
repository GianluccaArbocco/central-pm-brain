---
title: Skills
type: moc
module: 09-skills
status: under-review
owner: Gianlucca Arbocco
version: 0.1
last_reviewed: 2026-12-14
next_review: 2027-03-14
language: [en]
applies_to: [all-pms]
tags: [moc]
---
# Skills

Each Skill is a thin `SKILL.md` that links to the standards, templates and profiles it loads. Rules are never copied into a Skill. Structure: [[tpl-skill]].

Loading order: [[Knowledge-Index]] → the Skill → approved standards and templates it names → PM profile → only the Client Brain notes the task needs.

Shared rules for every Skill: never send or post without explicit approval; unconfirmed facts in [brackets] and listed back; no credentials in any output; never invent owners, dates, statuses or case details; one client's data per task.

## MVP (V2)
| Skill | Status |
|---|---|
| email-writer | Planned |
| meeting-to-actions | Planned |
| follow-up-manager | Planned |
| clickup-case-manager | Planned |
| client-presentation-builder | Planned |
| process-documenter | Planned |

The other 14 Skills from the master prompt are added after the MVP is validated.

## Refactor of existing Skills (approved 2026-12-15)
The two personal Skills keep working unchanged until the new versions are approved.

| From | Content | Moves to |
|---|---|---|
| gianlucca-email-drafts | Never send, read thread first, [brackets], no credentials, Gmail drafts | [[std-default-voice]], [[std-email]], email-writer |
| gianlucca-email-drafts | Personal style | [[comm-profile-gianlucca-arbocco]] |
| gianlucca-email-drafts | Client-specific rules and client list | Each client's vault (00-Profile) |
| betterez-support-case | Case template, S1-S3 severity, tags, draft-then-confirm | std-support-case (05, planned), clickup-case-manager |
| betterez-support-case | List and custom field ids | ref-clickup-ids (05, planned) |
| betterez-support-case | Personal tracker list | [[comm-profile-gianlucca-arbocco]] |
