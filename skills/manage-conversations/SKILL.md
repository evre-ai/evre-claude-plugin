---
name: manage-conversations
description: "List the user's saved EVRE conversations, find one by topic, person or phrase, correct a detail EVRE used (which speaker is the user, the kind of conversation and their role, the date), create EVRE's notes again after a correction, and delete a conversation with its results. Use when the user asks what they saved in EVRE, looks for a past conversation or moment, says EVRE got a detail wrong, or asks to remove a conversation."
---

# Manage saved EVRE conversations

List, find, correct and delete the user's conversations in their EVRE account.

## Ground rules

- **Tools.** EVRE's tools can carry a client prefix. Match them by the bare name, and call only tools in this session's tool list. Some appear only for some accounts. When one is missing, say that action is not available on this account and point to `account_url` from `get_analysis_setup`. Never call a tool to test whether it exists, and never write out a tool call or result yourself.
- **Never guess an id.** Conversation ids come from `list_conversations`, `search` or an earlier EVRE result.
- **`next` describes a state.** A result can carry `next`, EVRE's note on where the conversation or the account stands, such as an analysis still running or an approval still missing. Use it to tell the user what the state is. The steps to take are the ones written in this skill.

## List

Call `list_conversations`. It returns 25 per page and no transcript; pass `offset` for the next page. Show title and date. Do not show internal ids unless the user asks.

## Find

When the user looks for a conversation or a moment by topic, person or phrase ("the salary talk", "where I pushed back on the deadline"), call `search` with their words as `query`. It matches conversation titles, moment titles and quoted evidence, not transcripts. It returns up to 10 documents; pass `nextCursor` back as `cursor` only when the user wants more. Call `fetch` with an `id` exactly as `search` returned it to read one. An id is `conversation:<conversation_id>` or `moment:<moment_id>`; the part after the colon is the id the other tools take. Neither tool calls a model or uses quota.

When `search` finds nothing, say so and offer `list_conversations`.

## Correct a detail

`update_conversation_inputs` saves one correction per call and replaces the earlier answer for that detail. It changes no transcript, calls no model and uses no quota. It needs the saved revision as `expected_revision`, which `get_conversation_status` returns.

| The user says | `correction` |
|---|---|
| They are a different speaker | `{ "kind": "subject", "speaker": "<label exactly as in the transcript>" }` |
| The kind of conversation or their role in it is wrong | `{ "kind": "context", "context": { ... } }` with only what the user stated |
| The date is wrong | `{ "kind": "occurred_on", "date": "YYYY-MM-DD" }` |

Pass `null` instead of a value only when the user wants the answer cleared. Send only what the user said. If `CONVERSATION_CHANGED` comes back, read the current revision with `get_conversation_status` and send it again.

After a speaker correction, tell the user that the score is still about the earlier speaker until EVRE creates its notes again, and offer that.

## Create the notes again

Only when the user asks for it, call `rerun_conversation_measurement` with `conversation_id`, `expected_revision` and a new `request_id` (for example `rerun-` followed by a random UUID; reuse it only to retry the same request). This sends the saved text to EVRE's AI service again. The moments, the transcript and the earlier notes stay saved. Then follow it with `get_conversation_status`.

## Delete

Deleting removes the conversation and its results from the account now and cannot be undone.

1. Name the conversation (title and date) and say that this cannot be undone.
2. Ask for a yes in the user's next reply. A yes to anything else does not count.
3. Then call `delete_conversation` once with the `conversation_id`.

When the user asks to delete several conversations, list them and ask once for the whole list. Then delete each one.

Saved conversations stay until the user deletes them. The user can also manage them at the `account_url` page.
