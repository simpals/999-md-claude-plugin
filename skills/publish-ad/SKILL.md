---
name: publish-ad
description: "Publish a 999.md draft or a listing waiting for payment that the user chose, after showing the fee and getting confirmation. Use when the user asks to publish or post their 999.md ad."
---

# Publish a listing

Use the tools of the connected 999.md MCP server. If a tool answers that sign-in is required, follow the
connect-account skill. Answer in the language of the user.

1. Identify the listing and its state from the current operation or from `my_ads`. When it is ambiguous, ask the user
   to choose by title and ID.
2. Publish only on the user's explicit request, and only a listing in the DRAFT or NEED_PAY state. To estimate the fee,
   get `get_ad_form` for the subcategory and check the publishing terms for this listing. Publishing can be paid from
   the user's 999.md wallet: before any charge, show the cost and currency and get the user's confirmation. If the cost
   is unknown and a charge is possible, ask the user to check it on the listing's edit page at 999.md.
3. Call `publish_ad` with the exact `ad_id`. Show the returned state and the link when present. If the result is
   unclear, read the state again with `my_ads` before calling `publish_ad` again.
