# 3way.social MCP

Find and track link partners on the 3way.social backlink marketplace.

Discover relevant partner pages and check your domains, campaigns and existing deal status on 3way.social. The member server also exposes tools that can add or edit domains and campaigns, delete campaigns, send messages, and start or update deals. Marketplace deals may reserve or transfer credits.

This repository is a listing and connection guide for the hosted 3way.social MCP server. It contains no application source code.

## Connect

- **Remote MCP URL:** `https://app.3way.social/mcp`
- **Transport:** Streamable HTTP
- **Auth:** OAuth 2 (authorization code + PKCE, scope mcp:use) with Dynamic Client Registration. No API key. Sign in with your 3way.social account when your AI tool asks.
- **Account:** Join free, no card, at https://app.3way.social/auth/register.
- **Website / docs:** https://3way.social/for-ai-agents/
- **Privacy:** https://3way.social/privacy/
- **Terms:** https://3way.social/terms/

### Cursor

Add to `~/.cursor/mcp.json` (or the project's `.cursor/mcp.json`), or install the plugin from this repository:

```json
{
  "mcpServers": {
    "3way-social": {
      "url": "https://app.3way.social/mcp"
    }
  }
}
```

### Grok / Grok Bot

Add a custom MCP connector / plugin with the server URL `https://app.3way.social/mcp`, then complete the sign-in prompt.

### ChatGPT

In ChatGPT, add a custom connector (Plugins) with the server URL `https://app.3way.social/mcp`, choose OAuth, then sign in and approve access.

## Example prompts

- List my 3way.social domains and the services enabled for each one.
- List my saved campaigns and their statuses.
- Find relevant partner sites for my campaign topic 'home office productivity tips'. I'm researching only.

## Demo video

https://3way.social/demo/3way-social-chatgpt-demo.mp4

## License

MIT. The files in this repository (manifests, configuration and documentation) are MIT licensed. The hosted 3way.social service itself is a commercial product of BrellaCo and is governed by its own terms.
