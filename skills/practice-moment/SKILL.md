---
name: practice-moment
description: "Prepare to practise one moment EVRE found and open EVRE's own simulation for it: the situation, who the user will face, what to aim for and what success looks like, from EVRE's saved practice context, then the way into EVRE's simulation, by voice or on video. Use when the user wants to practise, rehearse or prepare for a moment EVRE found, or prepare for a similar conversation."
---

# Practise an EVRE moment

Prepare the user for one moment from their own conversation and send them into EVRE's simulation. EVRE runs the simulation itself on evre.ai, by voice or on video, with its own character and its own measurement. Your part is to set it up from EVRE's practice context and open the way in.

## Ground rules

- **Tools.** EVRE's tools can carry a client prefix. Match them by the bare name, and call only tools in this session's tool list. Never write out a tool call or result yourself.
- **EVRE runs the simulation.** In this workflow, do not act out the other person in this chat. The simulation on evre.ai is spoken, and it is where the practice is measured.
- **EVRE's context only.** Build the preparation from `get_moment_practice_context`. Do not invent facts about the other person or the situation. Where EVRE lists `unknowns`, say they are open.
- **No score.** Do not score, rate or predict how the user will do.
- **Language.** Use the user's language. EVRE's practice text comes in English and Turkish.

## 1. Choose the moment

You need a moment id. When the user has not chosen one, get the conversation's result and offer its moments by title. Ask which one in one question. A moment EVRE marks as something to improve (its `kind` in `get_conversation_result`, or `valence: "improvement"` in `get_moment`) is usually the most useful to practise, but the user chooses.

## 2. Read the practice context

Call `get_moment_practice_context` with the `moment_id`.

Practising a moment is part of EVRE's Pro plan. If the call returns `PLAN_REQUIRED`, say that this account's plan does not include it, and offer to go through the moment with `explain-moment` instead.

If `readiness` is `needs_speaker_selection`, EVRE does not know which speaker is the user. Ask the user, save the answer with the `manage-conversations` workflow when its tool is listed, then read the context again.

## 3. Prepare

Tell the user, briefly:

- **The situation**, from `practice.situationalSetup`.
- **Who they will face**, from `practice.counterpartContext`.
- **What to aim for**, from `practice.objective` and `practice.behavioralTarget`.
- **What success looks like**, from `practice.observableSuccess`.
- **The original moment**, from `evidence`, quoted word for word, so they see what they are doing again.

Answer questions about this context from what EVRE returned. When the user asks what they could say, point to EVRE's target and the original quote. Do not script their lines for them.

## 4. Open EVRE's simulation

The simulation starts on evre.ai, not in the EVRE view in the chat. Give the user a link to `https://evre.ai/conversations` with two query parameters: `lang`, which is `en` or `tr`, and `conversation`, which is the conversation's id from the practice context (`source.conversationId`). There the user opens the moment, selects "Create practice" ("Pratik oluştur" in Turkish) and, when it is ready, "Start simulation" ("Simülasyonu başlat").

EVRE prepares the practice the first time, so it can take a moment. The page shows what a practice uses from the account's allowance. If the page says practice is not open for the account, tell the user to keep the preparation above for their next real conversation. EVRE measures the simulation itself. After it, the user can ask how it went in EVRE, or bring a new real conversation to `analyze-conversation`.
