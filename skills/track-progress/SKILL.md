---
name: track-progress
description: "Show EVRE's development summary across the user's saved conversations: results by competency, the moments where the user did what the competency asks and the ones that came back, each with its quote, and EVRE's scores. Use when the user asks how they are doing over time, what keeps coming back in their conversations, or where they have improved."
---

# Track progress across conversations

Read EVRE's summary of the user's saved conversations and present it as EVRE gives it.

## Ground rules

- **Tools.** EVRE's tools can carry a client prefix. Match them by the bare name, and call only tools in this session's tool list. Never write out a tool call or result yourself.
- **EVRE's scores as they are.** Give each score exactly as EVRE returns it. Add no score, average, ranking, trend, trait or diagnosis of your own, and do not compare the user with other people.
- **Missing is not zero.** Where EVRE gives no score, because too few moments carry it, say that. Never show it as zero or as low.
- **Language.** Use the user's language. Each note carries a sentence in English and Turkish.

## 1. Check availability

Look for `get_development_summary` in your tool list. If it is not listed, the summary is not available on this account. Say so, and offer to go through single results with `review-result` instead. Do not call it to test.

## 2. Read the summary

Call `get_development_summary`. It calls no model and uses no quota.

The full summary is part of EVRE's paid plans. The free plan includes one short version, once. If the call returns `PLAN_REQUIRED`, say that this account's plan does not include the full summary and that the short one was already given, and offer to go through single results with `review-result`.

If it says there is nothing yet, tell the user the summary fills in as EVRE measures their saved conversations, and offer `analyze-conversation`.

## 3. Present it

1. **The overall score** and how many conversations it covers, as EVRE gives them.
2. **By competency.** For each competency EVRE lists: its score, or that there is none yet; then the moments where the user did what it asks and the ones that came back, each with its quote and the conversation it came from. Keep two or three quotes per competency unless the user asks for all.
3. **Per conversation.** Each conversation's score, when the user asks or when it helps.

Every measured conversation counts at once. If the user says a conversation should not count, or that EVRE read the wrong speaker in one, offer `manage-conversations`.

## 4. Next step

Name one moment that came back, with EVRE's own quote. When EVRE marks it as recurring, say it has come up more than once; do not call it the main, biggest or most important one. Offer `practice-moment` for it.
