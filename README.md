# Upgrade360

Connect your assistant to your Upgrade360 account: customer conversations, CRM, automations and sends. Includes ready-made skills for daily, weekly and month-end summaries, leads, money, the team, automations and the AI bot. Skills show each change first and act after your yes; tools act when called, and some send messages, delete items or block numbers.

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

Skills that change something, such as handing out leads, teaching the bot or tuning an automation, show each change first and make it only after you say yes. No skill sends a message to a customer. This promise is the skills': a tool itself acts as soon as your assistant calls it, so the list below says what each one does.

## What the tools can do

About half the tools only read. The others change something, and each is named below. Every tool publishes hints that say whether it only reads (`readOnlyHint`), may change or remove something (`destructiveHint`) or reaches outside the account (`openWorldHint`), so your assistant can ask you before it runs one; a tool does not ask you by itself. A tool acts only inside the signed-in agent's account and only as far as that agent may act in Upgrade360; some, such as stopping all sending (`set_all_sending_paused`) or starting the business scan (`start_business_scan`), are for the account's managers only.

**Messages that go out**

- `send_automation_test`: one real WhatsApp message of an automation, sent at once from its number to the one phone you give, and to no one else. Give your own or a test phone.
- `assign_conversations`: when you ask it to message the agent, one WhatsApp message to that agent's own phone, from the conversation's number.
- `notify_agents`: a push in the Upgrade360 phone app and a row in the bell for agents of the account. Never WhatsApp and never to customers.
- `request_missing_tool`: a request for a missing tool, sent to the Upgrade360 team.
- `set_ticket_link`: links a conversation to a ticket on the account's tracker board, or removes the link. A linked customer is told once the ticket is fixed, through the account's fixed-ticket queue; `close_ticket_notice` takes links out of that queue without telling the customer.
- `set_conversation_read`: marking a conversation read shows the customer blue ticks in their WhatsApp.
- Bot tests send nothing to anyone and perform no action: `open_ai_test_conversation`, `send_ai_test_message`, `continue_ai_test_action`, `test_ai_answer`, and `close_ai_test_conversation`, which also deletes the test.
- No tool writes a message into a customer's conversation. These change what customers receive from then on: `activate_standard_automation`, `set_automation_sending` and `set_all_sending_paused` (turning sending back on), `update_automation`, `edit_automation_message`, `save_automation_function`, `save_custom_automation`, `restore_timed_message`, `set_upcoming_send` (restoring a skipped send), `set_ai_on_number`, `set_ai_hours` (including the out-of-hours message the bot sends), `update_ai_instructions`, `set_ai_scenario_on`, `apply_ai_scenario_change`, `save_ai_knowledge`, `correct_ai_answer`, `review_ai_learned_item` (approving), `decide_business_scan_drafts` (approving) and `set_ai_exclusion`.

**Submitted to Meta**

- `save_template` makes a WhatsApp template, and `edit_automation_message` a new automation message on an official number; each is sent to Meta for review at once.

**Deletes and removals**

- In Upgrade360: `delete_internal_note` (team notes), `delete_reminder`, `delete_label` (removed from every chat), `delete_timed_message` (can be restored with `restore_timed_message`), `delete_automation_item`, `remove_automation_function`, `delete_custom_automation` (its saved versions are kept) and `delete_ai_knowledge`. These cannot be undone unless said here.
- `delete_automation_message` deletes an automation's message, its file and its WhatsApp template at Meta, unless another message uses that template.
- `review_ai_learned_item` (rejecting) and `decide_business_scan_drafts` (dismissing) delete a suggested bot answer for good.
- `rebuild_send_list` builds today's list of an automation again; hand changes to that list are lost.
- In the account's management system: `delete_task` deletes a task, `cancel_lesson_booking` cancels a customer's booked lesson (the system may tell the customer, and a late cancel may cost them) and `set_lead_status` can mark a lead lost.
- `set_template_hidden` only hides a WhatsApp template in Upgrade360: it stays at Meta, automations that use it keep sending it, and it can be restored.

**Blocking and stopping**

- `set_number_blocked` blocks or unblocks a number for every automation; `set_automation_blacklisted` does it for one automation.
- `set_all_sending_paused` stops all automation sending for the account and turns it back on; `set_automation_sending` pauses or resumes one automation or item; `set_timed_message_paused` one timed message; `set_upcoming_send` skips or restores one upcoming send, or leaves a customer out of today's list or takes them back in.

**The AI bot and access**

- `set_ai_on_number` turns the AI bot on or off for a number, `set_ai_paused_on_conversation` pauses or resumes it on one conversation, and `set_ai_exclusion` adds or removes a customer or label on its never / always list.
- `take_over_custom_automation` makes a custom automation run with the calling agent's access from now on.
- `preview_custom_automation` and `test_custom_automation` run a custom automation's code once on real data and send no message. On pilot accounts that code can also make changes through these same tools, and those changes are real.
- For Upgrade360's own admins only: tools that switch a connection into a customer's account to work there as its owner for two hours, and switch back. They are not listed to anyone else.

**Files from an address**

- `edit_automation_message`: a message of an automation can carry a picture, video, voice file or PDF. When you give it as a public https address, the server downloads that one file and stores it with the message. The address must answer within 15 seconds, must not redirect and must not point into a private network.

**Money**

- No tool pays, charges, refunds or moves money. Reads that go through some management systems' published API (`crm_call`, `crm_report`) are billed to the account by that system, and bot tests and the business scan use the account's AI allowance.

**Outside services**

- No Claude client, Claude or Claude Code, is listed the tools that call a service the account connected, at the address the account saved for it.
- On those clients, the only address a tool reaches that you or the account choose is a single file's, described under Files from an address.

**Everything else**

- The other changes work as the matching screen in Upgrade360 does. Conversations: `set_conversation_tags` (labels, status and priority), `set_conversation_pinned`, `set_conversations_archived` (also mirrored to the number's own WhatsApp), `rename_contact`, `save_internal_note`, `save_label`, `create_reminder`, `update_reminder`. Numbers: `rename_number`. The management system: `create_lead`, `create_task`, `update_task`, `add_customer_note`. Tickets: `create_ticket`. The AI bot: `create_ai_scenario`, `create_ai_scenario_from_template`, `resolve_scenario_setup_answer`, `start_business_scan`. Sends: `mark_recipient_sent` (records a send, sends nothing). And `set_my_status`, your own availability status.
