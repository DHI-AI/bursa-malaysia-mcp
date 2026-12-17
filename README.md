# Bursa Malaysia MCP server

A remote [MCP](https://modelcontextprotocol.io) server that gives AI apps the announcements of companies listed on Bursa Malaysia (KLSE), with validated key figures. Use it from Claude, ChatGPT, Microsoft Copilot Studio, Claude Code, Cursor or your own code.

**Server address:** `https://my-mcp.dhi-ai.com/mcp` (Streamable HTTP, OAuth)

This is a hosted service, so there is nothing to install. This repository holds the setup guide only; the server's source code is not published here.

> DHI-AI Pty Ltd builds and runs this server independently. It is not operated by Bursa Malaysia.

## What it can look up

| Tool | What it returns |
|---|---|
| `dhi_search_company` | Listed companies matching a name or ticker |
| `dhi_get_company_profile` | Listing, sector, market and financial year end |
| `dhi_list_announcements` | A company's announcements, newest first |
| `dhi_list_announcement_types` | Bursa Malaysia's announcement types, by name |
| `dhi_get_announcement` | One announcement and its documents |
| `dhi_get_announcement_text` | The full text of an announcement document |
| `dhi_get_patami` | Validated profit after tax and minority interest, by year |
| `dhi_get_audit_opinion` | Validated audit opinion and going-concern flags, by year |
| `dhi_get_pn17_status` | Validated PN17 (financially distressed) status, by year |
| `dhi_get_director_changes` | Validated board appointments, resignations and retirements |

Share prices and trading data are not included.

## Get started

1. [Create a DHI account](https://my-mcp.dhi-ai.com/account/signup). Approved accounts start with free credit.
2. Add the server to your AI app, as shown below.
3. Sign in with your DHI account when the app asks.

### Claude (claude.ai and Claude Desktop)

Open **Settings → Connectors → Add custom connector**, paste the server address, then click **Connect**.

### Claude Code

```bash
claude mcp add --transport http dhi https://my-mcp.dhi-ai.com/mcp
```

Then run `/mcp` in Claude Code to sign in.

### ChatGPT

In **Settings**, add a custom connector with the server address and choose **OAuth**.

### Microsoft Copilot Studio

In your agent, open **Tools → Add a tool → Model Context Protocol**. Paste the server address, then choose **OAuth 2.0** and **Dynamic discovery**.

### Cursor

Add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "dhi": { "url": "https://my-mcp.dhi-ai.com/mcp" }
  }
}
```

### Your own code

Create an API key on your [account page](https://my-mcp.dhi-ai.com/account) and send it as a bearer token:

```bash
curl https://my-mcp.dhi-ai.com/mcp \
  -H "Authorization: Bearer $DHI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## Questions to try

- Summarise Maybank's latest announcements and flag anything that mentions audit qualifications or going-concern issues.
- Has Top Glove had any board changes this year? Who joined and who left?
- What were the audited PATAMI and the audit opinion for Top Glove in its last two financial years?

## Pricing

You pay per record returned, with no subscription fee. Some tools are free, including company search and the list of announcements. See [current prices](https://my-mcp.dhi-ai.com/account/docs#tools).

## Links

- [Product page](https://dhi-ai.com/bursa-malaysia-mcp/)
- [Documentation](https://my-mcp.dhi-ai.com/account/docs)
- [Help and FAQs](https://my-mcp.dhi-ai.com/account/help)
- [Contact DHI](https://my-mcp.dhi-ai.com/account/contact)
- [Terms of use](https://my-mcp.dhi-ai.com/account/terms) and [privacy policy](https://my-mcp.dhi-ai.com/account/privacy)

The information is not financial, legal or investment advice.
