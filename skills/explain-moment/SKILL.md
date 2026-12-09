---
name: explain-moment
description: "Explain one moment EVRE found in a saved conversation: what happened, the exact quoted evidence, the turns around it, why EVRE chose it and what EVRE suggests practising. Use when the user asks about a specific moment, the evidence behind it, or why EVRE flagged a part of their conversation."
---

# Explain one EVRE moment

Read one moment from EVRE and walk the user through it, staying with EVRE's own observation and evidence.

## Ground rules

- **Tools.** EVRE's tools can carry a client prefix. Match them by the bare name, and call only tools in this session's tool list. Never write out a tool call or result yourself.
- **EVRE's words.** The observation, interpretation, reasons and practice target are EVRE's. Quote the evidence exactly. Add no score, rating, trait or diagnosis of your own.
- **Language.** Each moment carries its text in English and Turkish. Use the user's language.

## 1. Get the moment id

Moment ids come from `show_moments`, `get_conversation_status` or `get_conversation_result`. When the user describes a moment ("the part where I interrupted her"), get the result of that conversation first and match the description to a moment title. If more than one fits, ask which one. Never guess an id.

## 2. Read it

Call `get_moment` with the `moment_id`.

If `superseded` is `true`, the conversation has a newer version than the one this moment was found in. Say so before explaining it.

## 3. Explain it

In this order, briefly:

1. **What happened.** The moment's `title` and `observation`.
2. **The evidence.** Each quote in `evidence`, word for word, with its speaker label. Speaker labels come from the text the user gave and are not verified identities.
3. **The context.** The turns around it from `contextTurns`, when they help. Quote, do not paraphrase.
4. **Why it matters and why EVRE chose it.** From `interpretation`, `whyItMatters` and `selectionReasons`.
5. **What to practise.** From `practice`: the objective and the behaviour to try.
6. **Limits.** Any `limitations` EVRE gave, such as missing context.

Then offer to practise it with `practice-moment`.
