# EVRE for Claude

EVRE gives you feedback on conversations you had. Give it a meeting transcript, a one-on-one, a sales call, an interview or a message thread. EVRE finds the moments worth practising, ties each one to the exact quote it rests on, and measures the communication behaviour in the conversation by competency. Across conversations it shows where you do what a competency asks and what keeps coming back.

This plugin connects Claude to your EVRE account and adds seven workflows for it.

## What you can do

| Ask Claude | Workflow |
|---|---|
| "Here is my one-on-one with my manager. How did I handle the feedback?" | `analyze-conversation` |
| "Show me what EVRE said about last week's sales call." | `review-result` |
| "Why did EVRE flag the part where I interrupted her?" | `explain-moment` |
| "Let me practise that moment before Thursday." | `practice-moment` |
| "How am I doing across everything I saved?" | `track-progress` |
| "Delete the interview I saved yesterday." | `manage-conversations` |
| "Is EVRE connected? How much of my allowance is left?" | `getting-started` |

In Claude Code the workflows run as `/evre:analyze-conversation` and so on. Claude also picks them up by itself when your request fits.

## Setup

1. Connect EVRE when Claude asks, and sign in with your EVRE account in your browser. In Claude Code, open `/mcp`, choose EVRE and finish the sign-in. Sign-in uses OAuth on evre.ai.
2. Allow EVRE's AI analysis once, on EVRE's own page.
3. Give Claude a conversation and ask for EVRE's feedback on it.

You need an EVRE account. You can create one with Google, Microsoft or an email address, at [evre.ai](https://evre.ai) or while you connect. The free plan includes a limited number of conversation analyses. Practising a moment needs the Pro plan. The full progress summary needs a paid plan, and the free plan includes one short version.

If you also use the EVRE connector, it is the same server and the same account, and the workflows work with it.

## How it works

The plugin contains a connection setting and written workflows. It runs no code on your computer and has no hooks.

- **Connection.** The plugin points Claude at EVRE's server, `https://evre.ai/api/mcp`, and you sign in with OAuth in your browser. The plugin never sees or stores your sign-in details.
- **You decide what is sent.** Claude sends a conversation to EVRE when you ask for EVRE's feedback. If you only ask how a conversation went, Claude asks you first.
- **Analysis runs at EVRE.** EVRE analyses the conversation on its own service, with a cloud AI provider that processes it on EVRE's behalf. The scores, readings, moments and notes come from EVRE, and the workflows tell Claude to pass them on in EVRE's words without adding scores of its own.
- **Approval.** You allow EVRE's AI analysis once, on EVRE's own page, when you connect. Claude cannot allow it for you. If it is missing, Claude gives you the link to evre.ai and your conversation stays saved.

## Your data

- EVRE receives the conversation you ask Claude to send, with details such as its title, its date and which speaker you are. It never reads your Claude chat history or Claude's memory.
- Tell the other people in a conversation before you share it with EVRE.
- Conversations you save stay in your EVRE account until you delete them. You can delete one by asking Claude, or at evre.ai.
- **No copies to improve EVRE.** EVRE makes no copies of the conversations you send from Claude to improve EVRE, and does not use them to train AI models. This holds whatever your EVRE settings say.
- EVRE keeps service records that hold no conversation content, such as request counts, timings, versions, tool names and error codes.
- The plugin sends data only to EVRE's server above. EVRE's [privacy policy](https://evre.ai/privacy) explains what EVRE stores, how its AI service processes it and how long it is kept.

EVRE's feedback is made by an AI service and can be wrong. It describes behaviour in the conversations you give it, not your ability or character. It is not professional, legal, psychological or medical advice.

## If something does not work

- **EVRE is not connected.** Connect it in Claude's settings, or with `/mcp` in Claude Code, and sign in again.
- **The analysis does not start.** Ask Claude "Is EVRE connected?". It tells you whether the approval is missing or the allowance is used up.
- **EVRE took the wrong speaker as you.** Tell Claude which speaker you are and ask for a new score.

## Support

- Help: [evre.ai/personal/help](https://evre.ai/personal/help)
- Email: support@evre.ai

## Security

Do not report security issues in public GitHub issues. See [SECURITY.md](SECURITY.md).

## License

The files in this repository are licensed under the EVRE Plugin License in [LICENSE](LICENSE). The EVRE service, its analysis methods and its results are not part of this repository and are not licensed by it. Use of the service is governed by the [EVRE Terms of Service](https://evre.ai/terms). "EVRE" and the EVRE logo are trademarks of EVRE AI, Inc.
