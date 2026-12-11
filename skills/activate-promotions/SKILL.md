---
name: activate-promotions
description: "Show the prices of 999.md promotion services (booster, frame, top and others) for the user's own listing and activate the ones the user confirms. Use when the user asks to promote, boost or highlight their 999.md ad."
---

# Promotion services

Use the tools of the connected 999.md MCP server. If a tool answers that sign-in is required, follow the
connect-account skill. Answer in the language of the user.

1. Identify the user's listing with `my_ads` when its ID or ownership is not established. Call
   `get_promotion_settings` and check the listing state, the active services, the available products and their prices.
2. Offer the available options on request. Promotions are paid from the user's 999.md wallet: before activating, agree
   with the user on the exact service, its duration or schedule, its price and any repeated charges. For the booster
   show the price per click, the daily limit and the duration. To convert bani to MDL divide by 100; pass amounts to the
   tool in the units of its schema.
3. Only after the user's confirmation call `activate_promotions` with the `ad_id` and the settings of the agreed
   services only. Check the result and report what was activated and which amounts were confirmed. If the result is
   unclear, read the current state with `get_promotion_settings` before trying again.
