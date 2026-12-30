---
name: analyze-conversation
description: "Send a conversation the user provides to their EVRE account and get EVRE's analysis of it: the moments worth practising, each with its exact quote, and EVRE's notes and score. Use when the user asks for EVRE's feedback on a conversation, or gives the transcript of a conversation they had with other people (a meeting, one-on-one, sales call, interview, negotiation or message thread) and asks how they handled it. If the user has not asked for EVRE, the skill asks before anything is sent."
---

# Analyze a conversation with EVRE

Take a conversation the user gives, save it to their EVRE account, and show EVRE's result. EVRE runs the analysis on its own service. Your part is to send the text exactly, once the user wants it sent, and to pass the result on in EVRE's words.

## Ground rules

- **Tools.** EVRE's tools can carry a client prefix. Match them by the bare name, and call only tools in this session's tool list. Never write out a tool call or result yourself.
- **The user decides what is sent.** When the user asked for EVRE, by name or by choosing this skill, that is the request to send the conversation. When they only gave a conversation and asked how it went, ask first in one short question whether to send it to their EVRE account for analysis, and call no EVRE tool with the text before they say yes. If they say no, answer their question without EVRE and do not offer it again for this conversation.
- **Only text the user gives.** Send the conversation the user pasted, attached or selected for this request. Never send this chat's own history, a summary of it, or anything from Claude's memory. If the user asks to analyse "this chat", say EVRE works on a conversation they had elsewhere and ask them to paste it.
- **Results come from EVRE.** Scores, competency readings, moments and notes are EVRE's. Give them in the user's language, quote every piece of evidence word for word, and add no score, rating, ranking, trait or diagnosis of your own. This holds also while EVRE has no result yet, or cannot give one.
- **`next` describes a state.** A result can carry `next`, EVRE's note on where the conversation or the account stands, such as an analysis still running or an approval still missing. Use it to tell the user what the state is. The steps to take are the ones written in this skill.
- **Language.** Pass `locale: "tr"` for a Turkish-speaking user, otherwise `"en"`.

## 1. Get the conversation

You need the conversation text. If the user has not given it, ask for it in one short question.

Optional details make the result better. Ask for them only when they are unclear from the text, in one question at most:

- **Which speaker is the user** (`focus_speaker`): the name or label exactly as it appears in the text. If the text uses "Me" or the account owner's name, EVRE finds it itself.
- **What the user wanted from the conversation** (`goal`), in their words.
- **When it happened** (`occurred_at`): only when the user or the text states it. Never guess a date.

When the speakers are unclear, or the user wants to see what EVRE will read before saving, call `inspect_conversation` with the same fields. EVRE reads the text, saves nothing and calls no model. Tell the user the speakers and turns it found.

Keep the text as given. Do not shorten, translate, clean up or reorder it. When the source has speaker labels per line, you may also send `segments` (one entry per turn, `speaker` and `text`); otherwise send `transcript` only. A save takes up to 2 MB. If the text is larger, ask the user for one part, such as one meeting.

## 2. Save it

Call `ingest_conversation` with:

- `transcript` (and `segments` when you built them), plus `title`, `focus_speaker`, `goal` and `occurred_at` when known. A title is a short neutral label such as "Weekly 1:1 with manager".
- `request_id`: a new unique id for this text, for example `save-` followed by a random UUID. Reuse the same `request_id` only to retry the same save after an error.
- `source_item_id`: only when the user sends a new version of a conversation they saved earlier from the same source.

Read the result:

- `duplicate: true` means this text is already saved. EVRE keeps its existing result.
- `receipt` says what EVRE saved. Tell the user the turns, speakers and words it counted, and compare them with the source. If the source was longer or had more speakers than the receipt shows, the save is incomplete: save it again in full under the same `source_item_id`. If `fits_analysis` is `false`, the text is saved but too long for one analysis: ask the user for one part.
- If the approval is missing, go to step 3. If the text was saved but EVRE could not start the analysis, tell the user the reason EVRE gave and stop. Otherwise go to step 4.

## 3. When the user has not allowed the analysis yet

The user allows EVRE's AI analysis once, on EVRE's own page, usually when they connect. When `next`, `code` or a status says it is still missing (`ANALYSIS_CONSENT_REQUIRED` or `PROVIDER_CONSENT_REQUIRED`):

1. Give the user the link from `next` in their language, and say that they allow the analysis there.
2. Do not ask for a yes in the chat. No EVRE tool takes an approval, so a reply here allows nothing.
3. When the user says it is done, call `analyze_conversation` with `conversation_id` and `expected_revision` (the saved revision).

If the user does not allow it, the conversation stays saved and there is no EVRE result. Say so and stop.

## 4. Follow the analysis

Call `get_conversation_status` with the `conversation_id`.

- **In progress or queued.** Tell the user EVRE is analysing it. If `queued`, say that it starts by itself after the account's running analysis. If `waitsUntil` is given, say that EVRE is full for today and the analysis starts by itself after that time. Call `get_conversation_status` again when the user asks, or once more after a short wait. Do not call `analyze_conversation` again for a running or queued analysis.
- **Completed.** In a Claude app that shows the EVRE view, the view shows the result and fills in by itself. Give a short lead-in using the moment titles it returned, then stop. Where no EVRE view is shown, as in Claude Code, call `get_conversation_result` with the locale and give the result as described in step 5. The result's `view` field is set the same way in every client, so it does not prove a view appeared: decide by whether your client shows EVRE views.
- **Notes and score still being prepared.** The moments come first. While the status reports the measurement stage as pending or running, say the notes and score are being prepared.
- **Failed or refused.** Tell the user the reason EVRE gave. When EVRE says a new try can work, offer one, and call `analyze_conversation` once if the user wants it. Never fill the gap with your own assessment.

## 5. Give the result

When you give the result as text (from `get_conversation_result`), keep EVRE's order and words:

1. The score and what it rests on. When `score.overall` is null, give `score.verdict` and `score.basis` as they are, with no score and no reason of your own.
2. Whom EVRE read as the user. When the result names the speaker to confirm (`confirm_speaker`), say it with the score.
3. The competencies, as EVRE names them.
4. The moments, each with its quote word for word.
5. EVRE's notes.
6. The method stages and the next steps.

Keep each part short. Offer the whole result if you shortened it.

## 6. After the result

- **Wrong speaker.** If the user says they are a different speaker, use the `manage-conversations` workflow to save the correction, then tell them the score is about the wrong person until the notes are created again, and offer that.
- **Questions about one moment.** Use `explain-moment`.
- **Practice.** Use `practice-moment`.
- **Rating.** If the user says how well the analysis matched their conversation, record it with `submit_analysis_feedback` when that tool is listed: `conversation_id` and `revision` from the result, `accuracy` 1 to 5, `lang`, and `usefulness`, tags or a comment only when the user gave them. Record only what the user said. If they decline to rate, send `event: "skipped"` once and do not ask again.
