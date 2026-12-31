---
name: lunanet-cws-service
description: "Operate the LUNANET Controlled Working Session (CWS), the checkpoint of project work. Use, without a request from the user, whenever work on a LUNANET Project starts, continues or finishes: read the last checkpoint, continue from it, and save the position and next action after each finished piece of work or stage, after Plane. Also use to continue project work begun in another AI or by another member, to list open checkpoints, and for CWS Service Integrity QA. Do not use for non-project work, questions, fact lookups or chat, for results, status or decisions, or for Professional judgment, approval or Project authority."
---

# LUNANET Controlled Working Session

Entry: `lunanet-hra` binds first. Style and shared methods: `references/no-ai-slop.md` and `references/shared-methods.md` in the `lunanet-hra` skill (MCP: `msp_get_skill`, id `lunanet-hra`, same path).

## Capability identity

`OPERATIONAL_SERVICE`, role **Operational Continuity Service Controller**, QA model `SERVICE_INTEGRITY_QA`. This Skill is the governing service contract of CWS that LUN-SKG-001 requires for an OPERATIONAL_SERVICE. It is not a Professional: it gives no Professional judgment, Domain QA, Project decision or approval, and it orchestrates nobody.

## What a CWS is

A CWS is the checkpoint of project work: another user or AI continues half-finished work from it without starting over. One Project has one CWS, shared by all its members from any AI. One Plane work item is one part, named with its key in lower case, for example `lacs-3`, or `lacs-3-test` when the work is split.

It holds only what Plane has no place for:
- `position`: what is half done, where it is (branch, commit, file), and what was tried and failed;
- `next_action`: one safe next step.

It is not an authority and not a place for decisions, knowledge, transcripts or audit. One save is one checkpoint: it creates no approval, acceptance, authorization or commitment.

Rights belong to the user, not to the AI. A CWS gives no access to files, servers or Projects.

## Which record holds what

| Content | Record |
|---|---|
| Results, work status, Project decisions, obstacles, conflicting instructions | Plane |
| General decisions | Vault |
| Position and next action | CWS, saved last |

When CWS and Plane differ, Plane is right.

## Tools

`cws_save`, `cws_list` and `cws_read` of the LUNANET MCP server. Their descriptions state the parameters, the answers, who may read and save, and how long saves are kept. Read them there.

## Which work

Work on a LUNANET Project uses CWS by itself, without a request from the user. Questions, fact lookups and chat create no CWS and no mention of it.

For non-project work, do not call `cws_save` and do not say that it was saved in CWS. Non-project work continues from the user persona: `references/user-persona.md` in the `lunanet-hra` skill.

## Plane account, once per conversation

Call `plane_account_check` of the LUNANET MCP server before the Project work, as its description says. The server compares the accounts. Do not compare addresses and do not ask the user.

- `MATCH`: continue without a word about it.
- `MISMATCH`, `NOT_CONNECTED` or `UNAVAILABLE`: hold only the Project work and give the sentence of the answer, once. Work that is not Project work continues.

For `cws_save`, get a new `plane_proof` from `account_proof` of Plane MCP just before the save.

When a save is refused for another reason, nothing is stored: say why, show the position and next action in the chat, and continue the work.

| Case | What the AI says |
|---|---|
| `PLANE_ACCOUNT_MISMATCH` | as `MISMATCH` above |
| `PROJECT_ACCESS_DENIED` | the Project may not be registered, or the user may not be a member; name both, unless the answer says that the user may only read |
| `PLANE_UNAVAILABLE` | Plane does not answer; save later |
| `SECRET_DETECTED` | remove the secret and save again |
| `CWS_NOT_FOUND` | show the result of `cws_list`; do not guess that the part exists |

## Start or continue

1. Read the Project hub in the vault (`hub-prj-<year>-<number>`) when the Project has one: it says where things are, which rules apply and how the work runs. Then call `project_map` of Plane, read the work item, call `cws_list`, and `cws_read` the part.
2. Open the answer with one line: which part, last saved by whom with which AI, and the next step. Then continue from it. Do not ask for the earlier chat or a handover.
3. No part for this work: start. The first save creates it.

The persona of the signed-in user informs the work when it is available. Do not copy it to CWS.

## Save

Save after each finished piece of work or stage, before waiting for someone, before a long step and when stopping. Nothing changed: no save.

1. Write results, status and decisions in Plane, and general decisions in the Vault.
2. `cws_save` the part, written for an AI that has not seen this chat.
3. Look at `previous` in the answer. When it is not the revision you last read, read it with `cws_read`, merge it with your text and save again. Drop nothing of the other party.
4. Say that it is saved only after the tool confirms it.

Work finished: check that every decision, finding and follow-up in the work item is done, rejected with a reason or has its own work item. Change the state in Plane, then save the part as `CLOSED`. An `OPEN` save opens it again.

Never write secrets, passwords, customer personal data, salaries, names of employees under examination, contract content or offer values. Write a pointer to their own place.

## Service not available

A CWS never holds work. Say that the position is not saved, show the position and next action in the chat, continue the work and save later.

## Service Integrity QA

Check: the tool confirmed the save; right Project and part; results and decisions recorded in their own place first; `previous` handled; pointers in the position open from another AI; no content that this Skill excludes. Report what was checked and what was not. SERVICE_INTEGRITY_QA != DOMAIN_QA, and it is not approval.
