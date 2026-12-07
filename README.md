# Ezail for Claude

Ask your [Ezail](https://www.ezail.com) executive assistant from Claude. Ezail already knows your email, calendar, contacts, files, projects, reminders and connected tools, and it can act for you. This plugin lets Claude ask it questions about your own work and hand it tasks, without you switching apps.

## What's included

- **Ezail MCP server** (`https://www.ezail.com/mcp`) with three tools:
  - `ask_ezail`: ask your assistant a question or give it a task, in plain language.
  - `get_ezail_answer`: get the rest of a longer answer, such as a big inbox search.
  - `list_ezail_assistants`: your personal assistant and your teams' shared assistants.
- **Ezail skill**: tells Claude when to ask Ezail and how to write a good request.

## Setup

1. Install the plugin. In Claude Code:

   ```
   /plugin install ezail --marketplace ezailhq/ezail-plugin
   ```

   (or `/plugin marketplace add ezailhq/ezail-plugin`, then `/plugin install ezail@ezail`).
2. Connect the Ezail connector. A browser window opens: sign in to Ezail (or create an account at https://www.ezail.com) and click **Allow**.
3. Ask Claude something only your own accounts know.

You need an Ezail account with your email and calendar connected. Without a subscription you get 5 free questions from other agents.

## Example prompts

- "Ask Ezail what Anna said about the contract renewal last week."
- "Check with Ezail whether I'm free Thursday afternoon, and if so book 30 minutes with bob@acme.com about the Q3 plan."
- "What's on my calendar tomorrow? Ask Ezail."
- "Ask my team's Ezail assistant for the status of the launch checklist."
- "Have Ezail draft a reply to the last email from our accountant."

## Data and permissions

- Your questions, and any files you attach, are sent to Ezail at `https://www.ezail.com` only, over HTTPS, signed with an OAuth token for your account. Nothing is sent anywhere else by this plugin.
- Ezail answers with what it finds in your connected accounts. Everything Claude asks counts as your own request: when asked to, Ezail sends emails, accepts or books meetings and changes files for real.
- Questions and answers become part of your conversation history with Ezail, like any message you send it. How Ezail handles your data: https://www.ezail.com/privacy. Terms: https://www.ezail.com/terms.
- You can see and revoke Claude's access at any time on your Ezail account page under **Connectors**.

## Troubleshooting

- **Keeps asking you to sign in, or can't connect:** disconnect the Ezail connector, connect it again and click Allow.
- **"Free questions used up" or "no credits left":** check your plan on your Ezail account page.
- **A long answer stops at "still working":** Claude can call `get_ezail_answer` with the task ID to get the rest; Ezail also delivers it to your usual channel later.

## Support

Email hello@ezail.com or see https://www.ezail.com/mcp-server#help.
