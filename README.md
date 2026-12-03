# zetap plugin for Claude and Grok Build

zetap is a platform for food creators: a recipe site behind the bio link and auto-replies that answer Instagram comments, Instagram DMs and messages to a Telegram bot. This repository holds the zetap plugin: it connects your agent to the zetap MCP server at https://mcp.zetap.shop/mcp and adds five skills: recipe-site, recipes, auto-replies, instagram-insights and answer-customers.

## Install

In Claude Code:

```
/plugin marketplace add zetap-shop/connectors
/plugin install zetap@zetap
```

Then type `/mcp`, pick zetap and sign in with the code sent to your email. In Grok Build (formerly Cursor), the same repository works as a plugin marketplace: install the plugin from the directory, or copy `plugins/zetap` to `~/.cursor/plugins/local` and reload. The server is a plain remote MCP server, so any MCP client can use it without the plugin: connect steps are at https://mcp.zetap.shop/.

## Sign-in and your data

- You sign in with a code sent to your email, over OAuth 2.1. The plugin asks for no keys or tokens; a Telegram bot is connected on a zetap page in your browser.
- The plugin runs no code on your computer: no hooks, scripts, binaries or local servers. Its only network destination is mcp.zetap.shop over HTTPS.
- Instagram is read only here: nothing is posted or deleted on your account.
- Privacy Policy: https://zetap.shop/privacy. Terms of Use: https://zetap.shop/terms.

## Support

Write to support@zetap.shop.

## License

MIT, see [LICENSE](LICENSE).
