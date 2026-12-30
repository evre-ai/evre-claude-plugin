---
name: getting-started
description: "Check the EVRE connection and account access, explain what EVRE does with a conversation, and route to the right EVRE workflow. Use when the user is setting up EVRE, asks whether EVRE is connected, asks about their EVRE access, approval or quota, or is not sure where to start."
---

# Getting started with EVRE

Confirm that EVRE is connected, read the account's access, and send the user to the workflow that fits their goal. This skill only reads. It saves nothing and starts no analysis.

## Ground rules

- **Tools.** EVRE's tools can carry a client prefix (for example `mcp__plugin_evre_evre__get_analysis_setup` in Claude Code). Match them by the bare name. A tool exists only if it is in this session's tool list. Never write out a tool call or a tool result yourself, and never call a tool to test whether it exists.
- **Results come from EVRE.** Do not describe a score, rating or reading that EVRE has not returned.
- **Language.** Answer in the user's language. Pass `locale: "tr"` when the user writes Turkish, otherwise `"en"`.

## 1. Check the connection

Look for a tool whose name is `get_analysis_setup` or ends with it. Say in one short line whether it is in your tool list.

If it is not listed, make no EVRE call. Tell the user that EVRE is not connected in this session, and that they can add the EVRE connector in Claude's settings and sign in with their EVRE account. In Claude Code, when EVRE is added but not signed in, they can sign in from `/mcp`. Do not install anything, run a command or change a setting for them. Sign-in uses OAuth on evre.ai, in the user's own browser: never ask for sign-in details in the chat.

## 2. Read the account

Call `get_analysis_setup` once with the user's locale. Report only what it returns:

| Field | Tell the user |
|---|---|
| `ready` | Whether EVRE can analyse a conversation now. |
| `consent_required` | When `true`, the user has not allowed EVRE's analysis yet. Give the link from `next` in the user's language and say they allow it there, once. No EVRE tool takes an approval, so do not ask for a yes in the chat. |
| `quota` | How many analyses are used, out of how many, and for which period (`window`). A missing limit is "no limit given", never zero. |
| `account_url` | The page where the user manages their access and their saved conversations. Give it as a link. |

If the call fails, tell the user the reason EVRE gave, in plain words. For `PILOT_ACCESS_REQUIRED`, say the account does not have access to EVRE's personal space yet and that they can check it by signing in at evre.ai. For `NEW_ACCOUNTS_FULL`, say EVRE takes no more new accounts today and that they can try again tomorrow. Do not suggest a way around an access decision. Retry at most once, and only for `STORAGE_UNAVAILABLE`.

## 3. Explain what EVRE does

In two or three sentences: the user gives EVRE a conversation they had, such as a meeting transcript, a one-on-one, a sales call or a message thread. EVRE saves it to their account, finds the moments worth practising, and measures the communication behaviour in it, each finding tied to an exact quote. EVRE receives only the conversation the user asks to send, never this chat's history.

## 4. Route

| The user wants to | Use |
|---|---|
| Get feedback on a conversation they have | `analyze-conversation` |
| Look at a result again, or ask about it | `review-result` |
| Understand one moment and its evidence | `explain-moment` |
| Practise a moment before a similar conversation | `practice-moment` |
| See how they are doing across conversations | `track-progress` |
| List, correct or delete saved conversations | `manage-conversations` |

Ask only for what the next workflow needs first, usually the conversation text.
