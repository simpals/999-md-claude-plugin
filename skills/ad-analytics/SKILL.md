---
name: ad-analytics
description: "Show views, booster impressions, clicks, CTR and promotion spend of the user's own 999.md listings for a period. Use when the user asks how their 999.md ad performs or what its promotion cost."
---

# Listing statistics

Use the tools of the connected 999.md MCP server. If a tool answers that sign-in is required, follow the
connect-account skill. Answer in the language of the user.

1. Find the `ad_id` of the user's listing with `my_ads` when the user gave a title or when ownership is unclear.
   Statistics are available only for the user's own listings.
2. Call `get_ad_analytics`. For an explicit range pass `from_date` and `to_date` as YYYY-MM-DD. For a relative period
   use `period` (day, week or month), and `interval` for the breakdown. For several listings, request each by ID for
   comparable periods.
3. Show the available views, booster impressions, clicks, CTR and spend with their units and period. Label total views,
   today's views and period views by the actual fields of the answer. When the answer has `partial: true`, name the
   `unavailable_metrics` and leave those values empty, never zero. For detailed booster statistics use
   `get_booster_stats` when needed. Do not add booster spend again to totals that already include it.
