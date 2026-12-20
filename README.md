# EVRE for Claude

EVRE gives you feedback on conversations you had. Give it a meeting transcript, a one-on-one, a sales call, an interview or a message thread. EVRE finds the moments worth practising, ties each one to the exact quote it rests on, and measures the communication behaviour in the conversation by competency. Across conversations it shows where you do what a competency asks and what keeps coming back.

This plugin connects Claude Code to your EVRE account and adds seven workflows for it.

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

1. Install the plugin in Claude Code. In your shell:

   ```sh
   claude plugin marketplace add evre-ai/evre-claude-plugin
   claude plugin install evre@evre
   ```

   Or, in a Claude Code session: `/plugin marketplace add evre-ai/evre-claude-plugin`, then `/plugin install evre@evre`.

2. Sign in with your EVRE account. In Claude Code, run `/mcp`, choose the EVRE server (`plugin:evre:evre`) and finish the sign-in in your browser.

If you already added EVRE as a connector in Claude (Settings > Connectors), Claude Code uses that connector and skips the plugin's own copy of the same server. The workflows work with either one, and you do not need to sign in twice.

Claude on the web and the Claude desktop chat use the EVRE connector instead of this plugin: open Settings > Connectors, add a custom connector and enter `https://evre.ai/api/mcp`.

You need an EVRE account. EVRE's personal space is in early access and has a limited number of places. If your account has no access yet, Claude tells you so, and you can check your access by signing in at [evre.ai](https://evre.ai).

## How it works

The plugin contains a connection setting and written workflows. It runs no code on your computer and has no hooks.

- **Connection.** The plugin points Claude at EVRE's server, `https://evre.ai/api/mcp`, and you sign in with OAuth. The plugin never asks for or stores a password, key or token.
- **Analysis runs at EVRE.** When you ask for feedback, Claude sends the conversation text you gave to your EVRE account. EVRE analyses it on its own service. The scores, readings, moments and notes come from EVRE, and the workflows tell Claude to pass them on in EVRE's words without adding scores of its own.
- **Approval.** EVRE analyses a conversation only after your account has approved its analysis. If it has not, Claude shows you EVRE's approval text and waits for your answer.

## Your data

- EVRE reads only text you choose to give it. It never reads your Claude chat history or Claude's memory.
- Conversations you save stay in your EVRE account until you delete them. You can delete one by asking Claude, or at evre.ai.
- **Off unless you turn it on.** "Help us improve EVRE" is off until you switch it on, in your EVRE settings or when EVRE asks after a result. Approving analysis does not switch it on. While it is on, EVRE may use de-identified copies of your new conversations to improve its analysis, and EVRE's team may review them. Earlier conversations are included only if you choose. While it is off, EVRE makes no such copies. EVRE does not use these copies to train AI models without your separate permission. Switching it off stops new copies; copies already made stay.
- EVRE keeps service records that hold no conversation content, such as request counts, timings, versions, tool names and error codes.
- The plugin sends data only to EVRE's server above. EVRE's [privacy policy](https://evre.ai/privacy) explains what EVRE stores, how its AI service processes it and how long it is kept.

EVRE's feedback is made by an AI service and can be wrong. It describes behaviour in the conversations you give it, not your ability or character. It is not professional, legal, psychological or medical advice.

## Support

- Help: [evre.ai/personal/help](https://evre.ai/personal/help)
- Email: support@evre.ai

## Security

Do not report security issues in public GitHub issues. See [SECURITY.md](SECURITY.md).

## License

The files in this repository are licensed under the EVRE Plugin License in [LICENSE](LICENSE). The EVRE service, its analysis methods and its results are not part of this repository and are not licensed by it. Use of the service is governed by the [EVRE Terms of Service](https://evre.ai/terms). "EVRE" and the EVRE logo are trademarks of EVRE AI, Inc.
