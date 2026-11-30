# Ergora Specialists plugin

17 business specialists for Claude: sales, marketing, paid ads, content, ecommerce, entrepreneurship, business strategy, community, creator economy, design and UX, developer, finance, HR, leadership, business law, local marketing and PR. Ask a business question and Claude calls the matching specialist, which returns short summaries from a curated knowledge base of practitioners, books and research, each with a link to its source.

## What is in the plugin

- **Connector:** the Ergora Specialists remote MCP server at `https://ergora-specialists-gateway.contact-c9e.workers.dev/mcp` (Streamable HTTP, no sign-in). It has 19 read-only tools: one per specialist (`ergora_sales`, `ergora_marketing` and so on), `ergora_ask` across all of them, and `ergora_list_specialists`.
- **Skills:**
  - `ergora-business-question`: picks the right specialist for a question and answers with the sources.
  - `ergora-research-brief`: a short cited brief from two or three specialists.
  - `ergora-free-limits`: explains the free limits and what to do when one is reached.

## Free use

Use is free, with daily limits that reset at 00:00 UTC. There is no account, password or payment. Every result says how many queries are left today.

- From your own machine (for example Claude Code): 5 queries a day without an email, 30 a day with one.
- Through Claude's hosted connectors (claude.ai, desktop and mobile): requests come from Claude's shared network, so the allowance without an email is shared with other Claude users. Giving an email gets you your own daily allowance.

## What is sent, and what is kept

- **Each tool call sends** the question text, the number of results wanted and, only if you give it, your email. Nothing else from the conversation is sent.
- **The server keeps** daily counters to apply the limits, keyed by network (IP address or network block) and by email, and caches answers to identical questions for 24 hours. An email's use record is deleted 60 days after its last query.
- **Your email** is used only to count your queries. Ergora does not currently send emails to it or add it to any list.
- **The knowledge base** holds Ergora's summaries of public sources. Results link to the original pages.

Privacy policy: https://ergora.app/privacy

## Example prompts

- "What are proven ways to reduce cart abandonment on a Shopify store?"
- "How should a 10-person startup structure its first sales process?"
- "Give me a short cited brief on launching a DTC skincare brand: store, first paid ads and launch PR."
- "What do experts recommend for a first-time manager running one-to-ones?"

## Support

Open an issue at https://github.com/ergoracloud/ergora-specialists/issues.

## Licence

MIT. See `LICENSE`.
