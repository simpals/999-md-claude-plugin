---
name: upload-photo
description: "Upload photos for a 999.md listing from a Claude chat, a public image URL or a local image file, and add them to a draft or an existing listing. Use when the user gives photos for a 999.md ad."
---

# Upload photos

Use the tools of the connected 999.md MCP server. If a tool answers that sign-in is required, follow the
connect-account skill. Answer in the language of the user.

1. Upload each photo the user chose:
   - A public image URL: call `upload_photo` with that `url`.
   - A local image file in Claude Code: call `upload_photo_base64` with the content of the file in `data` and its name
     in `filename`.
   - An image attached to a chat in the Claude app: call `upload_photo_attachment` with that image in `file`, one image
     per call. It takes JPEG, PNG, GIF and WebP up to 20 MiB. If the tool is missing or the file cannot be sent, do not
     repeat the call: ask the user for a public link to the image, or to add the photo on the listing's edit page at
     999.md (`edit_url`).
   NEVER use `upload_photo_file`: it works only in ChatGPT.
2. Collect the confirmed `image_id` values in the order of the photos. If some uploads failed, say which ones and keep
   the successful results.
3. For a new listing pass the identifiers in `FEATURE_IMAGES`. To add photos to an existing listing of the user, first
   get its current images and its form, then update it with `create_ad` with its `ad_id`, category and required fields:
   `as_draft: true` for a draft, `as_draft: false` for a published listing. Keep the current photos when the user asks
   to add new ones. If the schema and the data do not confirm a safe update, give the user the edit link instead.
   Tell apart an uploaded file and a photo confirmed as saved in the listing.
