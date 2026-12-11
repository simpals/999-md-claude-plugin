---
name: submit-ad
description: "Create a 999.md listing draft from the user's details: category, form fields, price, region, contacts and photos. Use when the user wants to sell, rent or offer something on 999.md."
---

# Create a listing draft

Use the tools of the connected 999.md MCP server. If a tool answers that sign-in is required, follow the
connect-account skill. Answer in the language of the user.

1. Find the category and subcategory with `get_categories`. Get the form with `get_ad_form` and, when needed, the
   options with `get_feature_options` or `get_features_options`. Use the identifiers and types from the form.
2. Fill in the features, price, currency, region and contacts from what the user gave. Ask for every missing required
   field. If the form needs a description in Russian and in Romanian, write both from the same facts. Keep the contact
   method the user chose; if the form requires a phone number and the user wants chat only, explain the limit and ask.
3. For photos follow the upload-photo skill, then put the returned `image_id` values into the `FEATURE_IMAGES` field of
   the form.
4. Call `create_ad` with `as_draft: true`. Show the result and the `edit_url` when it is returned. If the user also asked
   to publish, continue with the publish-ad skill.
