# CloseBot Integrations: Which Path Fits HighLevel, HubSpot, or Your Own CRM, How to Connect It, and What the MCP Changes

CloseBot integrations take four forms: a native Source for HighLevel LeadConnector or HubSpot, a custom webhook channel, the API plus the free chat widget for everything else, and the MCP server at `https://api.closebot.com/mcp`. Which one you use depends on where your conversations already live.

HighLevel and HubSpot users are live in about five minutes with a Source. Anyone on a homegrown CRM needs a developer afternoon, or a shortcut through the widget. And if you mostly want to run the account from Claude, ChatGPT, or Codex, the MCP connects in about two minutes with no API key and gives you 127 tools across every sub-account your login can see.

Below are the exact clicks for each path, the limits that only surface after you've connected, and what changed in 2026.

## Which path fits your stack

| Your setup | Path to use | What it takes |
| --- | --- | --- |
| GoHighLevel, agency or sub-account | Native Source → HighLevel LeadConnector | OAuth, roughly five minutes per sub-account |
| HubSpot | Native Source → HubSpot | OAuth, roughly five minutes |
| Your own CRM with a send-message API | Custom channel (webhook) or the CloseBot API | Developer work on your side |
| A CRM with no dev time available | Free chat widget plus an outbound webhook | About 15 minutes, no code |
| You'd rather work from Claude, ChatGPT, or Codex | MCP server | About two minutes, no API key |

> Two plans cover most readers. Testing CloseBot on a single client is what the free tier is for: 100 AI replies a month, one seat, unlimited agents and account connections. Once a second client shows up you need the paid entry plan, where unlimited seats and the white-label client portal appear. Paid plans run month to month with a 7-day trial, and CloseBot does not refund beyond what the law requires, so use the trial rather than buying on faith. 👉 [Check the current CloseBot plans and pricing](https://app.closebot.com/a?fpr=li87).

## CloseBot plans at a glance

| Plan | Price | What you get | Who it's for | Get started |
| --- | --- | --- | --- | --- |
| Free | $0 | 100 AI replies/month, 1 seat, unlimited agents, unlimited account connections and uploads | Testing one client or one workflow | [Start on the free plan](https://app.closebot.com/a?fpr=li87) |
| Core | $64/mo | Up to 100k AI replies, unlimited seats, white-label client portal, rebilling of usage | Agencies reselling AI setters | [See Core pricing](https://app.closebot.com/a?fpr=li87) |
| Growth | Custom | HIPAA support, SLAs, quarterly audits, priority uptime | Regulated or large multi-client operations | [Ask about the Growth plan](https://app.closebot.com/a?fpr=li87) |

One thing to settle before you compare: CloseBot's published entry price has disagreed with itself through 2026. Trackers verified in November 2026 list the paid entry plan as Core at $64/mo, while CloseBot's own September post and plans page have been cited at $97/mo, or $81/mo billed yearly. Confirm the number at checkout rather than trusting any single figure, including these. Agency message usage is quoted at $0.012 per message and can be re-billed to clients.

## Native Sources: the path for HighLevel and HubSpot

CloseBot doesn't connect to SMS, Instagram DMs, or live chat directly. A Source is your CRM, and CloseBot borrows every channel that CRM already supports. Connect HighLevel and the bot answers across all of HighLevel's channels. Connect HubSpot and it works inside HubSpot's SMS, email, live chat, and other conversation channels.

Setup, in order:

1. In CloseBot, open **Agents ▸ Sources** and click **New Source**.
2. Pick **HighLevel LeadConnector** or **HubSpot**, then **Next → Connect**.
3. Authorize the workspace or sub-account in the OAuth popup. Log into that account in the same browser first, or you'll be asked to sign in mid-flow.
4. Back in CloseBot, tick **"Allow CloseBot to create/update fields."** Skip this and the agent can read your custom properties but can't write to them.
5. Click **Add Source**.

The limit that catches agencies: every Source attached to the same AI Workflow must carry the same field set. When you connect a second Source to a workflow, CloseBot adds the missing fields to the CRM for you. Convenient, and it also means the tool will write to your client's property schema. Where two clients' field sets genuinely diverge, separate workflows are cleaner than letting CloseBot reconcile them.

A single Agent can listen to several Sources. In the Agent AI Workflow, tick every Source it should monitor.

OAuth failures have one documented fix: log out of the CRM, clear cookies, log back in, then hit Connect again. It's a session problem rather than a permissions problem, and worth trying before you open a ticket.

HubSpot specifics are worth knowing if you're weighing the two. CloseBot receives events through the HubSpot app webhook and writes back with the HubSpot API, so contact properties update while the agent qualifies, and bookings land on HubSpot calendars with reschedule and cancel handled. Contact data stays in HubSpot. One CloseBot account can serve several HubSpot instances, which is the arrangement HubSpot partners tend to want.

👉 [Open CloseBot and connect your first Source](https://app.closebot.com/a?fpr=li87)

## The old HighLevel webhook workflow

If you find a CloseBot tutorial telling you to build a HighLevel workflow with a **Customer Replied** trigger and a **Webhook** action, you're looking at the 2024 method. It pointed at `https://api.closebot.ai/message/`, with an alternate AWS endpoint as a backup, and it worked by pushing every inbound message to CloseBot for a reply.

Recognize it, and don't build new accounts on it. The domain in current documentation is `api.closebot.com`, and the native Source above replaces the whole workflow. The one reason to keep the old pattern in mind is inheritance: if you take over an account where the bot answers on some channels and not others, a leftover Customer Replied workflow is a likely cause. The 2024 page also linked to a way to restrict replies to specific channels, which is still the question people ask when a bot starts answering where it shouldn't.

## Custom channels and self-built CRMs

The custom channel option has two hard prerequisites. Your system can POST inbound message events to an endpoint, and it exposes an API CloseBot can call to send replies. Meet both and the Custom Blank Source Channel (Webhook) setup applies. Miss either and you're into API work or the widget route.

CloseBot's own guidance for CRMs outside HighLevel, HubSpot, and LeadConnector is the widget route: run the free chat widget on your site, let the agent qualify and book, then use a webhook inside CloseBot to push the qualified lead into your CRM. No integration project, no OAuth.

The tradeoff is scope. A widget sees website visitors, so existing SMS or DM threads sitting in your CRM stay outside the bot's reach unless you build the custom channel. For a business whose leads all start as form fills or site chats, that's a fair trade. For one that lives in a shared SMS inbox, it isn't.

Developers who want the deeper version can use the CloseBot API to tie the product into a custom CRM directly.

## The MCP server: 127 tools, two minutes, no API key

The MCP is a remote Model Context Protocol server at `https://api.closebot.com/mcp`. It exposes 127 tools, still expanding, and the count maps closely to what you can do inside the app. Setup uses Dynamic Client Registration, so there's no API key to copy and no token to rotate. You sign in with your CloseBot login.

**In Claude:** open **Customize → Connectors → Add custom connector**, paste the URL, click connect, sign in when prompted. Start a new chat and ask which bots booked the most appointments last month.

**In Codex, ChatGPT, and other clients:** add `https://api.closebot.com/mcp` as a remote MCP server in settings, then sign in. Any client that supports remote MCP servers with sign-in connects the same way.

What the 127 tools cover, filtered for integration work rather than bot building:

- **Cross-account queries.** Every tool works across the sub-accounts your login can see, so "which clients had the biggest drop in bookings this month" is one prompt instead of a tab-by-tab audit.
- **Leads and conversations.** Search leads, read full conversation history, update custom fields, and send messages to one lead or in bulk.
- **Sources.** Manage sources, attach bots, and list calendars, channels, custom fields, and tags.
- **Analytics.** Query bookings, transfers, and message counts over any date range, pull execution logs, and ask why a specific message went out.

**Permissions.** The MCP can do anything your CloseBot account can do, and nothing more. A team member whose login can't change dangerous settings in the app can't change them through their assistant either. Every tool carries a read, write, or delete label, and most clients let you toggle individual tools. Want an analyst that only looks? Turn on read and leave the rest off.

**Billing.** MCP usage inside Anthropic, Codex, and similar platforms is free, with no separate MCP subscription. Cosmo, the in-app assistant, draws from your existing message segment count at your plan's rate.

**Two MCPs, two layers.** If you run on GoHighLevel you may already have its MCP connected. They answer different questions and work fine side by side.

|  | HighLevel MCP | CloseBot MCP |
| --- | --- | --- |
| Focus | CRM records | AI sales agents |
| Typical data | Contacts, opportunities, appointments | Bots, personas, conversation analytics |
| Best for | Looking up and updating CRM data | Building, testing, and comparing the agents that book |

Connect both and a single prompt can check a contact's pipeline stage and then read the CloseBot conversation that produced it.

👉 [Connect the CloseBot MCP to Claude or ChatGPT](https://app.closebot.com/a?fpr=li87)

## What you can do once it's connected

Three prompts CloseBot publishes as examples, all of which depend on the integrations above being live:

**Copy your best agent's behavior into your worst one.** The assistant pulls booking counts per bot, finds the top and bottom performers, reads both job flows side by side, and returns the differences that likely explain the gap. It can apply them as a new draft and run a test session before anything goes live.

**Chart your top three accounts, then A/B the personas everywhere else.** This chains ranking, charting, persona detection, and test setup in one request. CloseBot tracks which persona books more and can pick the winner.

**Find your best day for booked appointments over six months.** Useful for timing follow-up cadences and staffing, and it takes one prompt instead of a spreadsheet export.

Persona A/B testing, heatmaps, lead scoring, sentiment tracking, and topics analysis all require the Analytics add-on. The rest works on any plan.

## Where integrations break

- **Field mismatch across Sources.** One workflow, one field set. CloseBot fills gaps automatically, which is helpful right up until it writes a field your client didn't want.
- **OAuth session confusion.** Authorize the sub-account you're actually logged into. If it fails, clear cookies and retry before assuming a permissions problem.
- **Old endpoints.** `api.closebot.ai/message/` and the AWS fallback belong to the 2024 documentation. New builds should use a native Source.
- **Publishing before testing.** CloseBot's own advice is to have the assistant show you the changes it plans to make and run a test session before publishing to a live bot. This applies to MCP edits and in-app edits equally.
- **Industry tool boundaries.** Property data tools are US-only. Qualification and booking work internationally and in any language, and property data carries no extra cost on any plan.

## Picking your path

GoHighLevel agency → native Source, one per sub-account, separate workflows where client field sets differ. HubSpot user → native Source, and check that the bot's property writes land where your team expects. Self-built CRM with an engineering team → custom channel. Self-built CRM without one → widget plus outbound webhook. Anyone who wants to manage agents from Claude or ChatGPT → MCP, with read-only tools enabled for the first week.

Two things to confirm before you pay. Whether you need the Analytics add-on, since A/B testing and lead scoring sit behind it, and what the entry plan actually costs today given how often the published number has moved.

👉 [Compare CloseBot plans and start the 7-day trial](https://app.closebot.com/a?fpr=li87)

## FAQ

**Do I need an API key for the MCP?** No. CloseBot uses Dynamic Client Registration, so you sign in with your CloseBot account.

**Does the MCP cost extra?** There's no separate subscription. Usage inside third-party clients like Anthropic and Codex is free. Cosmo consumes message segments at your plan's rate.

**Can one connection reach multiple client accounts?** Yes, every tool works across the sub-accounts your login can see.

**Can the AI delete bots or message leads?** Only if your account permissions allow it and the relevant tool is switched on. Delete actions are labeled and can be disabled individually.
