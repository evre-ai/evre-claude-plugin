---
name: review-result
description: "Open a conversation the user already saved in EVRE and go through EVRE's result: the score and what it rests on, the competencies, the quoted moments, EVRE's notes and next steps. Use when the user asks to see an earlier EVRE result again, asks what EVRE said about a saved conversation, or asks a follow-up question about a result."
---

# Review an EVRE result

Find a saved conversation, show EVRE's result for it, and answer the user's questions from what EVRE returned.

## Ground rules

- **Tools.** EVRE's tools can carry a client prefix. Match them by the bare name, and call only tools in this session's tool list. Never write out a tool call or result yourself.
- **Results come from EVRE.** Give scores, readings, moments and notes in EVRE's words and in the user's language. Quote evidence word for word. Add no score, rating, ranking, trait or diagnosis of your own.
- **Answer from the result.** When the user asks why EVRE said something, answer from the quotes, the notes, the moment's reasons and the method stages EVRE returned. When the result does not say, tell the user that, rather than inventing a reason.
- **`next` describes a state.** A result can carry `next`, EVRE's note on where the conversation or the account stands, such as an analysis still running or an approval still missing. Use it to tell the user what the state is. The steps to take are the ones written in this skill.
- **Language.** Pass `locale: "tr"` for a Turkish-speaking user, otherwise `"en"`.

## 1. Find the conversation

When the user names a conversation without its id, call `search` with their words when that tool is available, else `list_conversations`, and match on title and date. `list_conversations` returns 25 per page; pass `offset` for the next page. If more than one could match, show the candidates (title, date) and ask which one. Never guess an id.

## 2. Show the result

- The `view` field in a result does not prove a view appeared; decide by whether your client shows EVRE views.
- In a Claude app that shows the EVRE view, call `show_moments` with the `conversation_id`. The view shows the quotes, notes and scores. Give a short lead-in from the moment titles it returned.
- Where no EVRE view is shown (Claude Code), or the user asks for the result in the chat, call `get_conversation_result` with the `conversation_id` and locale. Give it in EVRE's order: score and basis, the speaker EVRE read as the user, the competencies, the moments with their quotes, the notes, the method stages, the next steps. When `score.overall` is null, give `score.verdict` and `score.basis` as they are.
- If the call returns `MOMENTS_NOT_READY` or the result is not complete, call `get_conversation_status` and tell the user where the analysis is.

When `show_moments` or `get_conversation_status` returns `partial`, EVRE could not read part of the conversation. Say so with the result, as EVRE states it.

## 3. Answer follow-up questions

- **About one moment** ("why did EVRE pick this?", "what was the context?"): use the `explain-moment` workflow with the moment's id.
- **About a competency or the score**: answer from the result's own basis, notes and method stages. If the user disagrees, do not change or defend the score. Offer to record their view with `submit_analysis_feedback` when that tool is listed, or to correct a detail EVRE used (speaker, kind of conversation, date) with `manage-conversations`.
- **A detail is wrong** (wrong speaker, wrong kind of conversation, wrong date): use `manage-conversations`.
- **"What should I do differently?"**: give EVRE's next steps and the moments' practice targets. Offer `practice-moment` for one of them.
