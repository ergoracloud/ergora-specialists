---
name: ergora-business-question
description: Route a business question (sales, marketing, paid ads, content, ecommerce, startups, strategy, community, creators, design, engineering, finance, HR, leadership, business law, local marketing, PR) to the matching Ergora specialist tool and answer with its cited sources. Use when the user asks how to do something in running or growing a business and wants grounded, sourced guidance rather than general knowledge.
license: MIT
---

# Answer a business question with the right Ergora specialist

The `ergora-specialists` connector has one tool per business area. Each tool searches a curated knowledge base (practitioners, books, research) and returns up to 10 short summaries, each with its source URL. It does not write anything, browse the web or see the user's data: it only receives the question.

## 1. Pick the tool

| The question is about | Tool |
|---|---|
| prospecting, outreach, pipeline, closing, sales ops | `ergora_sales` |
| positioning, marketing strategy, growth, analytics | `ergora_marketing` |
| Meta, Google or TikTok ads, creative, media buying, attribution | `ergora_ads` |
| SEO, editorial, distribution, content strategy | `ergora_content` |
| Shopify, WooCommerce, DTC, conversion, retention, email and SMS | `ergora_ecommerce` |
| starting, validating, funding or scaling a business | `ergora_entrepreneurship` |
| competitive strategy, OKRs, planning | `ergora_business_strategy` |
| brand communities, engagement, moderation, events | `ergora_community` |
| audience growth, monetisation, personal brand | `ergora_creator` |
| product design, usability, brand, design systems | `ergora_design` |
| software craft, DevOps, architecture | `ergora_developer` |
| SaaS metrics, cash flow, valuation, fundraising | `ergora_finance` |
| hiring, culture, performance, employment | `ergora_hr` |
| managing teams, execution, feedback | `ergora_leadership` |
| contracts, IP, compliance, startup law | `ergora_legal` |
| local SEO, small business marketing | `ergora_local` |
| media relations, crisis comms, reputation | `ergora_pr` |

- If the question spans several areas, or you are unsure, call `ergora_ask` (all areas at once). It also takes an optional `vertical` to narrow it.
- `ergora_list_specialists` lists the areas and does not count towards the daily limit.

## 2. Call it well

- Pass the user's question as `query`, rewritten as a clear, specific search ("how to reduce Shopify cart abandonment with email" rather than "help").
- Leave `top_k` at the default 5 unless the user wants a broad survey (up to 10).
- One call is usually enough. Each call uses one of the user's free daily queries, so do not call several tools for the same point.
- Do not pass `email` or `subscribe` unless the user has given their email for that purpose (see the `ergora-free-limits` skill).

## 3. Answer

- Lead with the answer to the user's question, built from the returned insights, then list the sources you used with their URLs.
- Only state what the results support. The results are summaries: for detail or exact figures, point the user to the source URL.
- If nothing relevant comes back, say so and answer from general knowledge, clearly marked as not sourced, or suggest a different specialist.
- `ergora_legal` and `ergora_finance` results are general information, not legal or financial advice for the user's situation. Say so when the user is making a decision.
