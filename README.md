# Show a sample monday.com vendor board

The [monday.com integration](https://noca.ai/integrations/monday/) connects Noca to monday.com boards, items, and updates. This demo is a public page with a fictional Vendor intake board. The same connection can be used from Claude or ChatGPT through the [monday.com MCP server](https://noca.ai/mcp/monday/).

## What the demo does

The board has three fictional items: Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC. Each has a status. Changing a status downloads an updated board record. It does not sign in to a live monday.com account.

There is no public Noca URL yet. Add it to `demo_url` when the published view link loads without a sign-in.

## Flow

```mermaid
flowchart LR
  board[Sample Vendor intake board] --> status[Change a status]
  status --> file[Download updated record]
```

## Quick start

1. Read the prompt below.
2. Paste it into Noca and publish the page.
3. Change one item status and download the record.
4. Create a free Noca account if you need one: [sign up](https://app.noca.ai/signup?utm_source=github&utm_medium=referral&utm_campaign=monday-demo).

## The exact prompt

```text
Create a public page that shows a sample monday.com board named Vendor intake. Prefill three fictional items: Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC, each with a status. Changing a status downloads an updated board record. Do not connect a live monday.com account. No login.
```

## How it works

The prompt asks for the board shape, not a live connection. Noca builds the page from the fictional items. This repository stores the prompt and the product links. It does not call the monday.com API. A real monday.com connection can replace the sample items after the page works. When you publish the view URL, that link becomes the live demo.

## FAQ

### Where is the live demo?

A public view URL is added here after the board page is published in Noca. Until then, the prompt in demo/prompt.md is the demo.

### Does this demo connect to a live monday.com account?

No. It uses three fictional items so the demo does not need a paid monday.com sandbox. Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC are not real customers.

### What should happen when a status changes?

The page should download an updated board record. A dialog with only Done is not enough for this demo.

### Can I run monday.com actions from Claude or ChatGPT?

Yes, through the Noca MCP Server monday.com tools, once a real connection exists. Do not paste a workspace URL or a monday.com token into this repo.

### Why is there no monday.com API script?

A local script would not show the Noca monday.com integration. The published page is the demo. A live account can replace the sample items later.

### How is this different from the integration platform demo?

The integration platform demo calls a public REST API in batches. This demo is the monday.com board shape, with items and statuses, using fictional data.

## Related Noca products

- [monday.com Integration](https://noca.ai/integrations/monday/)
- [monday.com MCP Server](https://noca.ai/mcp/monday/)
- [Integration Platform](https://noca.ai/integration-automation/)
- [Noca Flows (Prompt to Flow)](https://noca.ai/prompt-to-flow/)
- Solution: [Vendor onboarding automation](https://noca.ai/solutions/vendor-onboarding/)
- Customer story: [All customer stories](https://noca.ai/customers/)
- Comparison: [Noca vs Zapier](https://noca.ai/compare/noca-vs-zapier/)

## About Noca

Noca is an AI business automation platform that combines apps, forms, document generation, e-signatures, workflows, AI agents and 60+ enterprise integrations (Salesforce, NetSuite, SAP, Priority, HubSpot, monday.com and more). Teams build with natural-language prompts and run their processes from ChatGPT, Claude and Grok through the Noca MCP Server.
