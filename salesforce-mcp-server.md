# Salesforce MCP server for ChatGPT and Claude

This Salesforce MCP server works with your own Salesforce login. Ask ChatGPT or Claude about leads, opportunities and accounts, run the reports you already saved, and log your work without opening a tab.

| MCP server | [Sales AI by CRM Connector](README.md) |
|---|---|
| Made by | CRM Connector, independent of Salesforce |
| Address | `https://sales-crm.mcp.crm-connector.com` |
| You connect with | A package an admin installs once, then your Salesforce sign in |
| Packages | AI Analyst reads, AI Agent also writes. Free to try first |
| More | [Salesforce on crm-connector.com](https://crm-connector.com/platform/ai-access/salesforce) |

## Reports and pipeline in plain words

Name a saved report and the assistant runs it, with its filters and totals. It adds up the pipeline per stage for any period, filters opportunities by amount, owner or close date, and looks through open leads by status or source. Custom objects, campaigns, products, price books and orders can be read too.

## Work that gets logged

With AI Agent the assistant creates and updates contacts, accounts, leads and opportunities, moves stages up to closed won or lost, adds products to an opportunity, writes notes, adds tasks, and logs the calls and meetings that took place. For a Marketing User it also builds campaigns and manages who is in them.

Converting a lead and emailing a contact or lead wait for your own approval.

## Your org stays in charge

The assistant works with the rights of the user who signed in. Fields that are mandatory in your org are asked from you before a record is made. Duplicates are avoided: an account is recognized by its name and a person by their email.

## Questions to start with

1. "Run my quarterly forecast report and tell me who is behind."
2. "Which leads came in from the website this week, and which have no task yet?"
3. "Move the Globex opportunity to Proposal and add a task for the contract on Monday."

## Connect Salesforce

A Salesforce admin installs the CRM Connector package once for the whole org, with the link on [our Salesforce page](https://crm-connector.com/platform/ai-access/salesforce). After that each user signs in with their own login. It works with Enterprise, Unlimited, Performance and Developer Edition, and with Professional Edition that has Salesforce's API add-on.

Next step: [add the server to ChatGPT, Claude or another MCP client](README.md#add-this-server).

---

[All systems of this server](README.md). Salesforce, ChatGPT and Claude are trademarks of their owners.
