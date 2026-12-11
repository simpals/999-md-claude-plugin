# 999.md plugin for Claude

Manage your own listings on [999.md](https://999.md/), the classifieds site of Moldova, from Claude.

With this plugin Claude can:

- search 999.md listings and the category catalog, without signing in;
- list the listings of your account and filter them by state;
- create a listing draft from your details, with photos;
- publish a draft you choose;
- show and activate promotion services for your listing;
- show views, booster statistics and promotion spend of your listings.

## What the plugin contains

The plugin holds no code that runs on your computer. It has:

- `.mcp.json` — connects Claude to the 999.md MCP server at `https://999.md/mcp` over HTTPS;
- `skills/` — instructions that tell Claude how to use the 999.md tools step by step.

Every request goes only to `https://999.md/mcp`, operated by Simpals. The plugin sends no data anywhere else.

## Connecting your account

Search works without an account. For your own listings, connect your 999.md account through OAuth:

- Claude on the web, desktop or mobile: Settings → Connectors → 999.md → Connect;
- Claude Code: run `/mcp`, choose `999-md`, then Authenticate.

You enter your login and password only on the 999.md sign-in page; Claude never sees them. Accounts with two-factor
authentication cannot sign in yet.

## Paid actions

Publishing a listing and activating promotions can be paid from your 999.md wallet. Claude shows the price and asks for
your confirmation before every paid action. The plugin cannot top up your wallet and never asks for card details.

## Photos

Claude uploads a photo from a public image link, or, in Claude Code, from a local image file. A photo attached to a
chat in the Claude app cannot be passed to 999.md yet: give a public link or add the photo on the listing's edit page.

## Privacy and support

- Privacy policy: https://999.md/ru/info/privacy-policy
- Terms of use: https://999.md/ru/info/rules
- Support: https://999.md/ro/support

## License

MIT, see [LICENSE](LICENSE).
