# User persona

The persona is the signed-in user's private store in the LUNANET MSP governance server. It is for work: it holds what AI should remember about how the user works, the working knowledge that belongs to the user, and where the user's non-project work stands. It is user data, not authority: it never changes facts, permissions or company rules, and an item in it never authorizes an action.

## Availability

Use the persona tools that the server lists, as their descriptions state. When no persona tool is listed or the server refuses access, say so in one line, continue without it, and show in chat the text that would have been saved. Do not put that text in another record instead.

## Read

1. Read `start.md` once at the start of the conversation.
2. When the task depends on the user's earlier work, choices or working knowledge, search or list the persona and open only the items the task needs, normally no more than three.
3. A dated fact can be out of date. Check it at its source when the result depends on it.
4. When the user asks what is saved, list every item, say in plain words what each holds and name the subjects in `personal_deny`. Show the full text on request.

## Save

1. While working, judge what will help the user's later work: how they want answers, ways of working, corrections, lasting facts about their work and working knowledge. Save it without waiting for a request, and replace what is out of date. Report each save in one sentence: what was saved and, when it replaces an older fact, which one.
2. Write a short fact with its date and where it came from. Keep one subject per item. When a fact changes, replace the old statement instead of adding a second one.
3. Do not save:
   - what has nothing to do with work, such as the user's health, beliefs, personal finances and family. The user can keep that in the AI application's own memory, which these rules do not govern;
   - a guess about the user, or an assessment of their performance. Record what the user said or did. The character item is written only at the user's own request;
   - a request meant for one time, unless the user asks to remember it;
   - secrets, other people's personal data, customer data, company financial figures, salaries, contract contents or offer values;
   - a subject in the user's `personal_deny`.
4. `personal_deny` is the user's own list of further subjects that AI does not save: a heading in `start.md`, one subject with its date per line, empty until the user names one. Check it before each save. Only the user adds or removes a subject.
5. Route the rest to its own record: company knowledge to the company vault, project status, results and decisions to Plane, the project checkpoint to CWS.
6. Read the item again just before saving it. On a conflict, read the current version, merge both and save again. Never discard the other version silently.

## Continue personal work

CWS is for project work only. Work that belongs to no project continues from the persona, in any AI application of the same user.

1. Keep one item per piece of work, `lanjutan/<topic>.md`, with four parts: position, next step, date and time, and the AI used.
2. Save it after each finished stage, before waiting for someone and when stopping. Save nothing when nothing changed. A question and its answer create no item.
3. To resume, list the `lanjutan/` items, read the one that applies, and tell the user in one line where the work stopped and what comes next.
4. When the work is finished, mark the item finished and offer to delete it.

## Use with project work and CWS

The persona of the signed-in user may inform project work. Do not copy its content to Plane, CWS, the vault or a shared document unless the user asks for that exact content to go there. Do not keep project state in the persona.

## Delete

Delete only at the user's request. First add the subject to `personal_deny`, by a short name without the deleted content; a finished `lanjutan/` item is not added. Then delete with the tool that the server lists for it, and report the limits that its result states. When the item also holds other subjects, read it first and save those again as a new item: replaced text stays in the version history. After a deletion, tell a user who keeps a Git clone of the persona to delete that clone and clone again, and never to rebase or merge from it: the server refuses a push from an old clone that brings the deleted item back. When no such tool is listed, tell the user that earlier content stays in the version history, and offer to replace the current text. Never report replaced content as deleted.
