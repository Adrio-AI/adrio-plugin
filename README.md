# Adrio plugin

Connect your coding agent to [Adrio](https://adrio.ai), the AI media buyer for
Meta ads. Create static and video ad creatives for your brand, research
competitor ads from the Meta Ad Library, and brief Spark, Adrio's creative
agent.

The plugin ships:

- the hosted Adrio MCP server (`https://api.adrio.ai/mcp`)
- one skill, `adrio`, that tells the agent how to use its tools

It follows the [Agent Plugins](https://agent-plugins.org/specification)
standard (`plugin.json`, `mcp.json`, `skills/`) and also carries the Grok Build
layout (`.grok-plugin/plugin.json`, `.mcp.json`). Both point at the same server.

## Install

- **Grok Build:** open `/plugin`, search for **Adrio**, and install.
- **Other clients:** add this repository as a plugin, or add the MCP server
  `https://api.adrio.ai/mcp` (Streamable HTTP) by hand.

On first connect the client opens Adrio sign-in in the browser. Sign in with
your Adrio account and approve access on the Adrio consent screen. Do not paste
a token into chat.

## Network endpoints and credentials

The plugin runs no local code. It connects only to `api.adrio.ai`:

- `https://api.adrio.ai/mcp`: hosted MCP server (Streamable HTTP)
- `https://api.adrio.ai/mcp/authorize`, `/mcp/token`, `/mcp/register`: OAuth
  2.1 with PKCE and dynamic client registration
- `https://api.adrio.ai/.well-known/oauth-authorization-server`: OAuth metadata

Credentials: an Adrio account. Scopes are `adrio:read`, `adrio:write` and
`adrio:spark`. No API key is stored in the plugin. Tools are limited to the
workspaces and brands the signed-in user belongs to.

Making ads uses Adrio credits. The skill tells the agent to ask for your
approval before any call that spends them.

## Example prompts

- "Make four static Meta ads for my newest product"
- "Find competitor ads that use a before-and-after hook"
- "Brief Spark to make a short video ad for my bestseller"

## Links

- Website: https://adrio.ai
- Docs: https://adrio.ai/docs/mcp
- Support: https://adrio.ai/contact
- Privacy: https://adrio.ai/legal/privacy
- Terms: https://adrio.ai/legal/terms

## License

The files in this repository are MIT licensed. Use of the Adrio service is
governed by the [Adrio terms](https://adrio.ai/legal/terms).
