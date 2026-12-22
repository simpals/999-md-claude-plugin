---
name: connect-account
description: "Connect a 999.md account to Claude through OAuth. Use when the user sets up the 999.md plugin, when a 999.md tool answers that sign-in is required, or when the session has expired."
---

# Connect a 999.md account

Search and the category catalog of 999.md work without signing in. Listings, drafts, publishing, promotions and
statistics of the user's own account need a connected 999.md account.

1. Tell the user to choose 999.md in the list of connectors in Claude and to connect it. Claude opens the 999.md
   sign-in page by itself. Never give the user a direct link to the sign-in page: without the connection parameters
   that page does not work.
2. On the sign-in page the user enters the login and password of their 999.md account (the same account as on 999.md
   and simpalsid.com) and confirms. Accounts with two-factor authentication cannot sign in here yet: say so if the user
   mentions a one-time code.
3. Check the connection: call `my_ads` with `limit=1` and `state=all`. A successful answer, an empty list included,
   confirms the account is connected.
4. If a tool still answers that sign-in is required, send the user back to step 1. NEVER ask for a password or a
   one-time code in the chat: they are entered only on the 999.md sign-in page.
