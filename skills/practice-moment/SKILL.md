---
name: practice-moment
description: "Prepare to practise one moment EVRE found and open EVRE's own rehearsal for it: the situation, who the user will face, what to aim for and what success looks like, from EVRE's saved practice context, then the way into EVRE's voice and video rehearsal. Use when the user wants to practise, rehearse or prepare for a moment EVRE found, or prepare for a similar conversation."
---

# Practise an EVRE moment

Prepare the user for one moment from their own conversation and send them into EVRE's rehearsal. EVRE runs the rehearsal itself, by voice and video, with its own character and its own measurement. Your part is to set it up from EVRE's practice context and open the way in.

## Ground rules

- **Tools.** EVRE's tools can carry a client prefix. Match them by the bare name, and call only tools in this session's tool list. Never write out a tool call or result yourself.
- **EVRE runs the rehearsal.** Do not act out the other person in this chat, and do not run a written rehearsal. EVRE's rehearsal is voice and video, and it is where the practice is measured.
- **EVRE's context only.** Build the preparation from `get_moment_practice_context`. Do not invent facts about the other person or the situation. Where EVRE lists `unknowns`, say they are open.
- **No score.** Do not score, rate or predict how the user will do.
- **Language.** Use the user's language. EVRE's practice text comes in English and Turkish.

## 1. Choose the moment

You need a moment id. When the user has not chosen one, get the conversation's result and offer its moments by title. Ask which one in one question. A moment EVRE marks as something to improve (its `kind` in `get_conversation_result`, or `valence: "improvement"` in `get_moment`) is usually the most useful to practise, but the user chooses.

## 2. Read the practice context

Call `get_moment_practice_context` with the `moment_id`.

If `readiness` is `needs_speaker_selection`, EVRE does not know which speaker is the user. Ask the user, save the answer with the `manage-conversations` workflow when its tool is listed, then read the context again.

## 3. Prepare

Tell the user, briefly:

- **The situation**, from `practice.situationalSetup`.
- **Who they will face**, from `practice.counterpartContext`.
- **What to aim for**, from `practice.objective` and `practice.behavioralTarget`.
- **What success looks like**, from `practice.observableSuccess`.
- **The original moment**, from `evidence`, quoted word for word, so they see what they are doing again.

Answer questions about this context from what EVRE returned. When the user asks what they could say, point to EVRE's target and the original quote. Do not script their lines for them.

## 4. Open EVRE's rehearsal

- **In a Claude app that shows the EVRE view:** call `show_moments` with the conversation's id. In the view, the user opens the moment and selects "Start rehearsal" ("Provayı başlat" in Turkish).
- **Elsewhere, such as Claude Code:** give the link `https://evre.ai/conversations?lang=<en or tr>&conversation=<conversation_id>`, using the conversation's id from the practice context (`source.conversationId`). There the user opens the moment and starts the rehearsal.

EVRE prepares the rehearsal the first time it is opened, so it can take a moment to start. If EVRE says rehearsal is not open for the account yet, tell the user that, and keep the preparation above as what they take into their next real conversation. EVRE measures the rehearsal itself. After it, the user can ask how it went in EVRE, or bring a new real conversation to `analyze-conversation`.
