---
name: ergora-research-brief
description: Write a short, cited research brief on a business topic that crosses several areas (for example a product launch touching marketing, ads, PR and finance) using two or three Ergora specialist tools. Use when the user asks for a brief, a plan outline or "what do the experts say" on a business decision and wants sources.
license: MIT
---

# Cited brief from several Ergora specialists

Use this when one specialist is not enough: a launch plan, a pricing change, entering a new channel, hiring a first team.

## Steps

1. Split the topic into at most three angles and match each to a specialist tool (see the table in the `ergora-business-question` skill). Example, "launching a DTC skincare brand": `ergora_ecommerce` (store and retention), `ergora_ads` (first paid campaigns), `ergora_pr` (launch coverage).
2. Tell the user which angles you will cover and that each costs one free query. Free daily allowances are small (see the `ergora-free-limits` skill and the "remaining today" line on each result), so three calls is the most a brief should use.
3. Call each tool once with a specific query for its angle, `top_k` 5.
4. Write the brief:
   - one paragraph on the overall picture;
   - one short section per angle with the two or three most useful points;
   - where sources disagree, say so;
   - a "Sources" list with every URL you used, grouped by angle.
5. Keep to what the results say. Anything you add from general knowledge is marked as such.

## Do not

- Do not call more than three specialist tools for one brief without asking the user first.
- Do not present summaries as quotes. They are Ergora's summaries of the source; the URL is the original.
