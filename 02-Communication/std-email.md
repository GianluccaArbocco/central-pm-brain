---
title: Email standard
type: standard
module: 02-communication
status: under-review
owner: Gianlucca Arbocco
reviewers: [Jazmin Badillo]
version: 0.1
last_reviewed: 2026-12-15
next_review: 2027-06-15
language: [en, es]
applies_to: [all-pms]
tags: [communication, email]
---
# Email standard

How PMs write, reply to and follow up on email. The [[std-default-voice]] rules always apply; a PM's Communication Profile adds their own greetings, phrasing and closings.

## Before writing
1. Read the whole thread, not only the last message.
2. Check ClickUp and Slack for anything already agreed or pending.
3. List what the email must answer or ask.

## Recipients
- **Reply:** to the latest sender; CC everyone else on the thread, except the PM's own addresses.
- **New email:** To = people who must act; CC = people who need to know.
- Never add a new external recipient without the PM confirming it.

## Subject (new emails)
Descriptive, so the email can be found later: `<Topic> - <Project or product>`.
Examples: "Seguimiento sesión de descubrimiento - TerraOS", "Review of scenarios and MVP scope definition".
Replies keep the original subject.

## Body
1. **Greeting:** first name for one person; a group greeting for several ("Hola equipo," / "Hi team,").
2. **Opening:** thanks if it fits, otherwise straight to the purpose.
3. **Body:** short paragraphs; questions numbered; data as labelled lines.
4. **Next steps:** who does what, by when (or `[date to confirm]`).
5. **Closing:** one line inviting comments or confirming next contact. No typed signature; Gmail adds it.

## Types
| Type | Must include |
|---|---|
| Follow-up after a meeting | Thanks, summary of decisions, action items with owners and dates, next meeting |
| Answer to a client question | Direct answer first, then context; what we still need from them |
| Request to the client | What we need, why, by when, in a numbered list |
| Status update | Done, in progress, blocked, next steps |
| Escalation | Impact, what has been done, what is needed, by when (see std-escalation-message, planned) |
| Reminder / chase | Reference to the earlier message, the pending item, a clear new ask |

## Drafting with Claude
- Drafts are saved as **Gmail drafts**, never sent automatically.
- After drafting, Claude reports the subject, a one-line summary, every `[bracket]` to fill and the Gmail link.

## Example (neutral voice)
> **Asunto:** Seguimiento sesión de descubrimiento - TerraOS
>
> Hola equipo,
>
> Muchas gracias por el espacio de hoy. Les comparto un resumen de lo conversado y los próximos pasos.
>
> Acuerdos:
> 1. [Acuerdo 1]
> 2. [Acuerdo 2]
>
> Próximos pasos:
> - [Responsable]: [acción] antes del [fecha].
>
> ¿Podrían confirmarnos [dato pendiente]?
>
> Quedamos atentos a sus comentarios.

## Related
[[std-default-voice]] · [[tpl-pm-profile]] · [[moc-communication]]
