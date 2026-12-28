# Bursa Malaysia MCP server: company data and announcements

A remote [MCP](https://modelcontextprotocol.io) server that gives AI apps company data on companies listed on Bursa Malaysia (KLSE): their announcements to the exchange, company profiles, and validated key figures such as PATAMI, audit opinion, PN17 status and director changes. Use it from Claude, ChatGPT, Microsoft Copilot Studio, Claude Code, Cursor or your own code.

**Server address:** `https://my-mcp.dhi-ai.com/mcp` (Streamable HTTP, OAuth)

This is a hosted service, so there is nothing to install. This repository holds the setup guide and a plugin for Grok Build (see below); the server's source code is not published here.

> DHI-AI Pty Ltd builds and runs this server independently. It is not operated by Bursa Malaysia.

## What it can look up

All 10 tools only read data.

| Tool | What it returns | Cost |
|---|---|---|
| `dhi_search_company` | Listed companies matching a name or ticker | Free |
| `dhi_get_company_profile` | Listing, sector, market and financial year end | Free |
| `dhi_list_announcements` | A company's announcements, newest first | Free |
| `dhi_list_announcement_types` | Bursa Malaysia's announcement types, by name | Free |
| `dhi_get_announcement` | One announcement and its documents | Free |
| `dhi_get_announcement_text` | The full text of an announcement document | Per page |
| `dhi_get_patami` | Validated profit after tax and minority interest, by year | Per record |
| `dhi_get_audit_opinion` | Validated audit opinion and going-concern flags, by year | Per record |
| `dhi_get_pn17_status` | Validated PN17 (financially distressed) status, by year | Per record |
| `dhi_get_director_changes` | Validated board appointments, resignations and retirements | Per record |

**Coverage:** announcements start in January 2025. Yearly figures (PATAMI, audit opinion and PN17 status) start from financial year 2025, so each company has one or two years so far.

Not included: share prices, trading volumes or real-time market data.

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

### Grok Build, Grok Bot and the Cursor plugin

This repository is also a plugin, `dhi-bursa-malaysia`, for Grok Build and the Cursor and Grok Bot marketplaces. It adds the server and a skill that tells the AI when and how to use the tools. When the app first connects, sign in with your DHI account.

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
- What were the audited PATAMI and the audit opinion for Top Glove in financial year 2025?

## Pricing

You pay per record returned, with no subscription fee. Some tools are free, including company search and the list of announcements. See [current prices](https://my-mcp.dhi-ai.com/account/docs#tools).

## Limits and errors

Each account can make a set number of requests a minute, and retrieve a set number of records a day and a month. Free tools do not count towards the record limits, and failed requests are not charged.

| What happened | What you get |
|---|---|
| Not signed in, or a revoked key | HTTP 401 |
| Credit used up | HTTP 402 |
| Too many requests, or a record limit reached | HTTP 429, saying when to try again |
| Unknown company or announcement, or a value out of range | A tool error that says what to fix |

See [all error messages](https://my-mcp.dhi-ai.com/account/help#errors).

## The plugin in this repository

| File | What it does |
|---|---|
| `.mcp.json` | Points the AI app at the server address above |
| `.cursor-plugin/plugin.json` | The plugin's manifest for Cursor and Grok Build: name, version, description, logo |
| `.grok-plugin/plugin.json` | The same details, for the Grok Build plugin catalog |
| `assets/logo.svg` | The plugin's logo |
| `skills/bursa-malaysia/SKILL.md` | Tells the AI when and how to use the 10 tools |

The plugin runs nothing on your computer: no scripts, hooks or downloads. Its only network endpoint is `https://my-mcp.dhi-ai.com/mcp`. It needs no API key: you sign in with your DHI account (OAuth) when the app first connects, and the app keeps the sign-in. Calls are charged to your DHI account as described under Pricing.

## Links

- [Product page](https://my-mcp.dhi-ai.com/account/home)
- [Documentation](https://my-mcp.dhi-ai.com/account/docs)
- [Support and FAQs](https://my-mcp.dhi-ai.com/account/help)
- [Contact DHI](https://my-mcp.dhi-ai.com/account/contact)
- [Terms of use](https://my-mcp.dhi-ai.com/account/terms) and [privacy policy](https://my-mcp.dhi-ai.com/account/privacy)

The information is not financial, legal or investment advice.

## License

The files in this repository are licensed under the [MIT License](LICENSE). Use of the hosted service is governed by DHI's [terms of use](https://my-mcp.dhi-ai.com/account/terms).
