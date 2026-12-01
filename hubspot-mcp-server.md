# HubSpot MCP server for ChatGPT and Claude

Ask ChatGPT or Claude what is in your HubSpot pipeline, which contacts need attention and which invoices are still open, and update your portal from the same chat. One MCP server connects it.

| MCP server | [Sales AI by CRM Connector](README.md) |
|---|---|
| Made by | CRM Connector, independent of HubSpot |
| Address | `https://sales-crm.mcp.crm-connector.com` |
| You connect with | Your HubSpot sign in |
| Packages | AI Analyst reads, AI Agent also writes. Free to try first |
| More | [HubSpot on crm-connector.com](https://crm-connector.com/platform/ai-access/hubspot) |

## Pipeline, contacts and activity

Contacts are found on several properties at once, the ones you made yourself included. Contacts are counted per lifecycle stage and open deals per stage, with their total. The assistant reads the notes, tasks, calls and meetings behind a record, what a record is linked to, and the open tasks of the whole portal.

With AI Agent it creates and updates contacts and deals, moves deals through your stages, adds line items, writes notes and tasks, logs calls and meetings, and links records to each other.

## Quotes, invoices and payments

Read quotes and invoices with their lines and payments, count them per status and add them up. What customers owe by age, and your sales per customer and per product, are worked out from your invoices.

A new quote or invoice starts as a draft. Opening an invoice, recording a payment and voiding wait for your own approval, and a payment is never more than what is still due.

## Questions to start with

1. "Add up my open deals per stage and show the five biggest."
2. "Which contacts became a lead this week, and who owns them?"
3. "Log my call with Anna de Vries and create a task to send her the proposal on Friday."

## An automation to try

"When a deal in HubSpot is won, add a task called Kick-off call, due in two days." You approve the rule once in the chat and from then on it runs in the background.

## Connect HubSpot

Sign in to HubSpot from CRM Connector, choose per record type whether the assistant may read or also write, and [add the server to your assistant](README.md#add-this-server). One agent works in one portal.

---

[All systems of this server](README.md). HubSpot, ChatGPT and Claude are trademarks of their owners.
