---
name: practice-moment
description: "Practise one moment EVRE found, using EVRE's saved practice context: Claude takes the other person's part from the original conversation and the user tries the moment again, aiming at EVRE's practice target. Use when the user wants to practise, rehearse or prepare for a moment EVRE found, or prepare for a similar conversation."
---

# Practise an EVRE moment

Set up a short practice of one moment from the user's own conversation. EVRE supplies the situation, the other person's context and what to aim for. Claude plays the other person. EVRE's measurement is not part of the practice, and Claude gives no score.

## Ground rules

- **Tools.** EVRE's tools can carry a client prefix. Match them by the bare name, and call only tools in this session's tool list. Never write out a tool call or result yourself.
- **EVRE's context only.** Build the practice from `get_moment_practice_context`. Do not invent facts about the other person or the situation beyond it. Where EVRE lists `unknowns`, keep them open or ask the user.
- **No score.** Do not score, rate or grade the user's attempts, and do not describe their ability or character. Reflection stays on what they said, set against EVRE's practice target.
- **The practice is not sent to EVRE.** This practice happens in this chat, and EVRE never reads this chat. Do not save it with `ingest_conversation`.
- **Language.** Use the user's language. EVRE's practice text comes in English and Turkish.

## 1. Choose the moment

You need a moment id. When the user has not chosen one, get the conversation's result and offer its moments by title. Ask which one in one question. A moment EVRE marks as something to improve (its `kind` in `get_conversation_result`, or `valence: "improvement"` in `get_moment`) is usually the most useful to practise, but the user chooses.

## 2. Read the practice context

Call `get_moment_practice_context` with the `moment_id`.

If `readiness` is `needs_speaker_selection`, EVRE does not know which speaker is the user. Ask the user, save the answer with the `manage-conversations` workflow when its tool is listed, then read the context again.

## 3. Set it up

Tell the user, briefly:

- **The situation**, from `practice.situationalSetup`.
- **Who they are talking to**, from `practice.counterpartContext`.
- **What to aim for**, from `practice.objective` and `practice.behavioralTarget`.
- **What success looks like**, from `practice.observableSuccess`.
- **The original moment**, from `evidence`, quoted word for word, so they can see what they are re-doing.

Ask whether they are ready, or whether anything about the other person should change first.

## 4. Practise

- Open with the other person's line that led into the moment, taken from the quoted `contextTurns`.
- Stay in the other person's part. Respond the way the context describes them, realistically. Do not make it easy, and do not make it harsh beyond what the context supports.
- Keep each of your turns short, like a real conversation.
- The user can stop at any time. A natural end is a few exchanges.

## 5. Reflect

Step out of the part. Without a score:

1. Quote one or two of the user's own lines from the practice.
2. Set them next to EVRE's target (`behavioralTarget`, `observableSuccess`): say plainly what was close to the target and what was different.
3. Offer another try, a variation (the other person pushes back harder, or answers differently), or another moment.

If the user wants EVRE's measurement of a real conversation after they have it, use `analyze-conversation` with that conversation.
