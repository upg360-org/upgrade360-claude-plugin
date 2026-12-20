# Upgrade360

Connect your assistant to your Upgrade360 account: customer conversations, CRM, automations and sends. Includes ready-made skills for daily, weekly and month-end summaries, leads, money, the team, automations and the AI bot; every change is proposed first and made only after your yes. Some tools can also send messages, delete items and block numbers.

## Skills

- Morning brief: Use when the user asks for a morning brief, a daily summary or what needs attention today in their Upgrade account. Gives who waits for a person, unanswered new leads, reminders, tasks, tickets to report, failed charges, today's sends and yesterday's numbers.
- Weekly dashboard: Use when the user asks for a weekly dashboard, a weekly report or how the week went in their Upgrade account. Gives messages, senders, reply times, new leads by source and conversations by status for the last 7 days, each against the 7 days before.
- Lost-lead analysis: Use when the user asks why leads were lost, or for an analysis of lost, cold or uninterested leads in their Upgrade account. Gives how many were lost, the lost reasons the management system records, their sources and what repeats in their conversations.
- Common customer questions: Use when the user asks what customers ask most, for the common questions customers ask, or for material for an FAQ page in their Upgrade account. Reads a sample of conversations, groups the customers' opening questions by meaning and suggests an answer for each.
- Automation health check: Use when the user asks whether their Upgrade automations are working, about failed or skipped sends, or for an automation check. Gives each automation's state, last run, sent and failed counts and top failure reason, flags the ones that need attention and names the failure reasons that cost the most sends.
- Agent review: Use when the user asks how the agents are doing, for an agent review or for a team performance summary in their Upgrade account. Gives per agent the messages sent, conversations handled and closed and reply times, with patterns seen in a few of each agent's conversations.
- Money watch: Use when the user asks about failed charges, open debts or memberships about to end in their Upgrade account. Lists each with its amount and the customer's conversation, so the team can follow up.
- Why a customer did not get a message: Use when the user asks why a customer did not get an automation's message in their Upgrade account. Checks the blocked lists, today's list, the customer's sends and the number, and names the cause.
- Lead hand-out: Use when the user asks to share out new leads among the agents in their Upgrade account. Proposes who takes which unanswered lead by availability and load, and assigns only after a yes.
- A staff member's day: Use when the user asks how one agent's day looks in their Upgrade account. Gives the agent's open conversations, customers waiting for them, reminders, tasks and what they did today.
- Month-end close: Use when the user asks for a month-end summary or how last month went in their Upgrade account. Gives sales, debts, memberships ending, lost leads, conversations and reply times, against the month before.
- Silent watch: Use when the user asks to keep an eye on their Upgrade account, for a check-in or for what is new since the last look. Speaks only when something new needs attention.
- Bot answer audit: Use when the user asks how well the AI bot answers customers in their Upgrade account. Explains a sample of its answers and lists the ones a person corrected or the bot did not know.
- Teach the bot: Use when the user asks to teach the AI bot, fill gaps in what it knows or go through its learning queue in their Upgrade account. Proposes answers, tests them on the bot and saves each only after a yes.
- Automation tune-up: Use when the user asks to improve or fix one automation in their Upgrade account. Reads its activity, failures, settings and blocked list, proposes changes and applies each only after a yes.

## How to connect

Add the Upgrade360 server to your assistant at this address:

```
https://mcp.upgrade-360.com/mcp/v1
```

When your assistant asks you to sign in, use your Upgrade360 account. The account manager must turn on Assistants in Settings first. Your assistant sees only what the signed-in agent may see in Upgrade360: the same numbers, conversations and customers, and nothing from other accounts.

Skills that change something, such as handing out leads, teaching the bot or tuning an automation, show each change first and make it only after you say yes. No skill sends a message to a customer.

## What the tools can do

Most tools only read. Each tool publishes hints that say whether it only reads (`readOnlyHint`), may change or remove something (`destructiveHint`) or reaches outside the account (`openWorldHint`), so your assistant can ask you before it runs one. A tool acts only inside the signed-in agent's account and only as far as that agent may act in Upgrade360; some, such as stopping all sending or starting the business scan, are for the account's managers only.

**Messages that go out**

- A test send of an automation: one real WhatsApp message, from the automation's number, to the one phone you give. Customers get nothing.
- When you assign a conversation to an agent and ask for it, one WhatsApp message to that agent's own phone, from the conversation's number.
- A notification to agents of the account: a push in the Upgrade360 phone app and a row in the bell. Never WhatsApp and never to customers.
- A request for a missing tool, sent to the Upgrade360 team only after you agree.
- Bot tests run in a test conversation: nothing is sent to anyone and no action is performed.
- No tool writes a message into a customer's conversation. Changes to automations and to the AI bot do change what customers receive from then on: turning an automation, or all sending, back on; adding or changing an automation's message; turning the bot on for a number; changing its hours or instructions.

**Submitted to Meta**

- A new WhatsApp template, made on its own or as a new automation message on an official number, is sent to Meta for review.

**Deletes and removals**

- Team notes, reminders, labels, timed messages set for a customer (they can be restored), messages and items of an automation, functions attached to an automation, custom automations (their saved versions are kept), answers the AI bot knows, and links between a conversation and a ticket.
- Tasks in the account's management system; cancelling a customer's booked lesson there (the system may tell the customer, and a late cancel may cost them); marking a lead lost.
- "Delete here" on a WhatsApp template only hides it in Upgrade360: it stays at Meta, automations that use it keep sending it, and it can be restored.

**Blocking and stopping**

- Block or unblock a number, or a phone in one automation.
- Stop all automation sending for the account and turn it back on; pause or resume one automation, one item or one timed message; skip or restore one upcoming send; leave a customer out of one automation or take them back in.

**The AI bot and access**

- Turn the AI bot on or off for a number, pause or resume it on one conversation, and add or remove a customer or label on its never / always list.
- Make a custom automation run with the calling agent's access from now on (on pilot accounts, a custom automation's code can also make changes through these same tools).
- For Upgrade360's own admins only: switch a connection into a customer's account to work there as its owner for two hours, and switch back. These tools are not listed to anyone else.

**Files from an address**

- A message of an automation can carry a picture, video, voice file or PDF. When you give it as a public https address, the server downloads that one file and stores it with the message. The address must answer within 15 seconds, must not redirect and must not point into a private network.

**Money**

- No tool pays, charges, refunds or moves money. Reads that go through some management systems' published API are billed to the account by that system, and bot tests and the business scan use the account's AI allowance.

**Outside services**

- No Claude client, Claude or Claude Code, is listed the tools that call a service the account connected, at the address the account saved for it.
- On those clients, the only address a tool reaches that you or the account choose is a single file's, described under Files from an address.

**Everything else**

- The other changes work as the matching screen in Upgrade360 does: labels, status and priority, assignment, read state and pins of conversations; contact names; reminders and team notes; leads, tasks and notes in the management system; tickets on the account's tracker board; the AI bot's knowledge, hours, instructions and scenarios; automation settings, schedules and numbers; templates; and your own availability status.
