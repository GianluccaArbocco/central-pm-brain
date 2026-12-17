---
title: How to use the Central PM Brain
type: reference
module: 00-home
status: under-review
owner: Gianlucca Arbocco
version: 0.1
last_reviewed: 2026-12-14
next_review: 2027-03-14
language: [en]
applies_to: [all-pms]
tags: [onboarding]
---
# How to use the Central PM Brain

## Finding things
1. Open [[Home]] and go to the module.
2. Each module opens with a Map of Content (`moc-…`) listing its notes and their status.
3. Only notes with `status: approved` are standards. `draft` and `under-review` notes are work in progress.

## Getting updates
Obsidian pulls the latest version from GitHub every time it starts (Git plugin, *Pull on startup*). If you've been in Obsidian a long time, run **Git: Pull** from the command palette (Cmd+P).

## Proposing a change
1. Write your proposal in `11-Contributions` using [[tpl-proposal]], or edit the note directly on a new branch.
2. Commit and push with GitHub Desktop, then open a **pull request** on GitHub.
3. The module's Knowledge Owner reviews it (see [[std-governance]]). Once approved, the Vault Administrator merges it and adds a line to [[CHANGELOG]].

Never push straight to `main`. Never put client data in this vault: it belongs in that client's own vault.

## Data separation
- This vault: standards, templates, Skills, anonymized lessons.
- Client vaults (one per client): stakeholders, cases, meetings, metrics, client rules.
- Never copy one client's information into another client's vault or into this one.
