---
name: ergora-free-limits
description: Explain the Ergora Specialists free daily limits and handle a limit or rate-limit message from an ergora_ tool. Use when a tool says a limit was reached, when the user asks how many queries they have left, or before passing an email to the tools.
license: MIT
---

# Ergora Specialists free limits

## The limits

- Use is free and limited per day. Limits reset at 00:00 UTC. There is also a ceiling of about 30 requests a minute.
- Every result ends with how many queries are left today. Rely on that line rather than on fixed numbers, and tell the user when it gets low.
- How much is free depends on how Claude reaches the server:
  - From the user's own machine (for example Claude Code): 5 queries a day without an email, 30 a day with an email.
  - Through Claude's hosted connectors (claude.ai, the desktop and mobile apps): requests come from Claude's shared network, so the allowance without an email is shared with other Claude users and can run out early in the day. With an email the user gets their own allowance (currently 10 a day).
- `ergora_list_specialists` does not use a query.

## The email

- The email is optional. It only gives the user their own daily allowance; there is no account, password or payment.
- Only pass an email the user has given you for this purpose. If a limit is reached, you may tell the user once that adding an email gives them their own allowance, and let them decide.
- Once given, pass it in the `email` argument on each call in the conversation.
- Leave `subscribe` unset. Ergora does not currently send update emails.

## When a tool returns a limit message

- Daily limit: tell the user today's free limit is used and that it resets at 00:00 UTC. If they have not given an email, mention once that an email gives them their own allowance. Then answer from general knowledge, clearly marked as not sourced, if that helps.
- Too many requests in a short time: wait about a minute before trying again. Do not retry in a loop.
- Service-wide limit or temporary unavailability: say the service is busy and suggest trying later. Do not retry repeatedly.
- Pass on a link in the message only if the user asks where to find more.
