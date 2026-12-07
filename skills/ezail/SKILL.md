---
name: ezail
description: Ask the user's Ezail assistant about their email, calendar, contacts, files, projects, reminders, connected tools (Notion, Slack, Linear, HubSpot…) and team, or hand it a task such as drafting or sending an email, booking a meeting or saving a file. Use when you need information about the user's own work that you can't see yourself, or when they ask you to get something done through Ezail.
---

# Ezail

Ezail (https://www.ezail.com) is the user's AI executive assistant. It can read and act on their email, calendar, contacts, drive, wiki, projects, reminders and connected tools, and it can reach the shared assistants of their teams. You talk to it in plain language through the Ezail tools of this plugin.

## When to use it

- The user asks about something only their own accounts know: "What did Anna say about the renewal?", "Am I free Thursday afternoon?", "What's the status of the launch checklist?"
- The user asks you to get something done through Ezail: reply to an email, book a meeting, set a reminder, save a file to their drive.
- Not for general knowledge, coding or anything you can answer yourself.

## Tools

- `ask_ezail` with `message`: the question or task. Write it like you would to a human assistant, with names, dates, the context it needs and what you want back. Pass `assistant` with a team's name to ask that team's shared assistant; leave it empty for the user's own. `attachments` (base64, 3 MB in total) hands it files, which it saves to its drive.
- `get_ezail_answer` with `task_id` and `cursor`: the rest of an answer. Ezail answers quick questions within the call. When `status` is `running` or `waiting` (a long inbox search, a browser task), call it again with the cursor you got, and tell the user what's still in progress.
- `list_ezail_assistants`: the user's personal assistant and their teams' assistants, with their email addresses.

## Rules

- Everything you send counts as the user's own request. Ezail can send emails, accept or book meetings and change files, so only ask it to act when the user asked for that, and say exactly what to do.
- Pass the answer on faithfully; it's written in Markdown. Files and images come back as download links.
- If a tool says the user isn't signed in, ask them to connect Ezail (sign in and click Allow). If it says the free questions or the credits are used up, tell the user what it says.

## Terminal agents

Agents with a shell can also use the `ezail` command line tool (`npm install -g @ezailhq/cli`, then `ezail login` and `ezail ask "…"`). See https://www.ezail.com/mcp-server.
