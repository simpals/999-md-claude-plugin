---
name: my-ads
description: "List the listings of the connected 999.md account and filter them by state (active, hidden, expired, draft, blocked). Use when the user asks about their own 999.md ads or before any action on one of them."
---

# My listings

Use the tools of the connected 999.md MCP server. If a tool answers that sign-in is required, follow the
connect-account skill. Answer in the language of the user.

1. Call `my_ads` with the state the user asked for: all, active, hidden, expired, draft or blocked. Use `query`,
   categories and sorting when the user names them. For the next page use `skip` and `limit` (up to 50).
2. Show the title, state, price and link of each listing when they are present. When the list is empty, name the
   filters that were applied. When several listings match, ask the user to choose one before any action on them.
