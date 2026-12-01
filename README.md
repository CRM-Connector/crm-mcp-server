# Sales AI by CRM Connector: the CRM MCP server for ChatGPT and Claude

![Sales AI by CRM Connector](icon.png)

An AI agent in your CRM. Ask about contacts, deals and your pipeline, add notes and follow-ups, and move deals on, from ChatGPT, Claude or another MCP client that signs in with OAuth.

**Address:** `https://sales-crm.mcp.crm-connector.com`

## CRMs it works with

| System | Good for |
|---|---|
| [GoHighLevel](gohighlevel-mcp-server.md) | Sub-accounts with opportunities, calendars, conversations and invoices |
| [HubSpot](hubspot-mcp-server.md) | Contacts, deals, activities, quotes and invoices |
| [Salesforce](salesforce-mcp-server.md) | Leads, opportunities, saved reports and campaigns |
| [Pipedrive](pipedrive-mcp-server.md) | Deals, leads, emails and projects |
| [Zoho CRM](zoho-crm-mcp-server.md) | Deals, leads, quotes and your own modules |
| [Zoho Bigin](zoho-bigin-mcp-server.md) | Team pipelines, contacts and companies |
| [Microsoft Dynamics 365](microsoft-dynamics-365-mcp-server.md) | Opportunities, quotes and price lists |
| [monday.com](monday-mcp-server.md) | CRM boards and any other board |
| [Teamleader Focus](teamleader-focus-mcp-server.md) | Deals, quotations, projects and time |
| [Copper](copper-mcp-server.md) | People, companies and opportunities |

## What people ask it

- "Which deals should close this month, and which have no next step?"
- "Prepare me for my call with Globex: last notes, open deals, open tasks."
- "Add a follow-up task to the ten oldest open deals."

That last one is shown to you as a list first and is done once you agree.

## How to start

Follow [Add this server](#add-this-server), then say: "Set up an AI agent for my CRM." The assistant plans it with you and gives you the link to connect your CRM. Read how [you stay in control](#you-stay-in-control).

## Add this server

All you need is its address. The connection is Streamable HTTP and you sign in with OAuth, so there is no key to paste in your assistant. Choose the way that fits your assistant and your plan with its maker.

### In ChatGPT

1. Open [crm-connector.com/platform/mcp](https://crm-connector.com/platform/mcp) and add CRM Connector to ChatGPT from there.
2. Sign in with your CRM Connector account. No account yet? You make one in the same window.
3. Say what you want, for example "Set up an AI agent for Pipedrive."

### In Claude

1. In Claude's settings, open Connectors and add a custom connector.
2. Paste `https://sales-crm.mcp.crm-connector.com` and confirm.
3. Claude asks you to sign in the first time it needs your account.

### In another MCP client

Add a remote server with the same address and choose Streamable HTTP. A client that supports OAuth opens the sign in by itself.

### Then connect your system

The assistant plans an agent with you and hands you a link. There you connect your system, with its own sign in or a key you make there, and choose what the agent may do. Each system page says which of the two it is.

## You stay in control

- **You choose what it may do.** Per kind of record: off, read, or read and write. AI Analyst reads. AI Agent also makes changes.
- **You see a change first.** It is proposed with what was there and what will be there, and made after your yes. If somebody changed the record in the meantime, their work is kept.
- **Some things wait for a page of their own.** Messages to your customers, payments, voids and changes to your setup wait for your approval in CRM Connector, outside the chat. Notifications your system sends by itself keep running as you set them.
- **You can look back.** Every change is kept for 90 days with its before and after, and can be undone where your system allows it.
- **It never deletes a record.**
- **You can stop at any time.** Pause an agent, or disconnect an assistant under Settings, AI Assistants.

Automations follow the same idea: the assistant writes the rule, you approve it once, and you can pause it whenever you like. One that messages your customers is approved on its own page.

Before you switch an agent on you can try it for free, once per system: it reads up to 100 records and makes up to 25 changes. Messages, payments and automations start once it is on. Prices are on [crm-connector.com](https://crm-connector.com/platform/pricing/ai-agents).

## If something does not work

- **The assistant asks you to sign in again.** Do so with the same CRM Connector account.
- **Your system no longer accepts its key or sign in.** Open the link the assistant gives you, then save a new key or sign in again. The agent keeps its settings.
- **It says it may not change something.** Open the agent's settings in CRM Connector, or ask the assistant to switch it on for you.
- **Anything else.** Write to [support@crm-connector.com](mailto:support@crm-connector.com), also for a question about security.

## Privacy, terms and support

The assistant receives what it needs to answer your question, under your own agreement with OpenAI, Anthropic or the maker of your client. It never receives a password or sign in of yours.

- [Privacy policy](https://crm-connector.com/privacy-policy)
- [Terms of use](https://crm-connector.com/terms-of-use)
- Help: [support@crm-connector.com](mailto:support@crm-connector.com) or [the contact page](https://crm-connector.com/contact)

## Our other MCP servers

- [Realty AI by CRM Connector](https://github.com/CRM-Connector/real-estate-crm-mcp-server): real estate CRM
- [Service AI by CRM Connector](https://github.com/CRM-Connector/field-service-mcp-server): field service
- [Accounting AI by CRM Connector](https://github.com/CRM-Connector/accounting-mcp-server): accounting
- [Help Desk AI by CRM Connector](https://github.com/CRM-Connector/help-desk-mcp-server): help desk
- [Marketing AI by CRM Connector](https://github.com/CRM-Connector/email-marketing-mcp-server): email marketing
- [Workspace AI by CRM Connector](https://github.com/CRM-Connector/google-sheets-mcp-server): spreadsheets
- [Integrations by CRM Connector](https://github.com/CRM-Connector/integrations-mcp-server): two systems kept in sync

## About this repository

This is the user guide of the MCP server. It holds documentation; the product itself runs as a service. All rights reserved, see [LICENSE](LICENSE). Names of other companies and products, ChatGPT and Claude among them, are trademarks of their owners. CRM Connector is independent and not affiliated with them.
