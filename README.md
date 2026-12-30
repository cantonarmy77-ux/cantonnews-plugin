# CantonNews plugin

Ask your AI assistant about the Canton Network and get answers with sources and dates. The plugin connects it to [CantonNews](https://cantonnews.org) and adds four skills. It is free, read-only and needs no account or API key.

## Try asking

- What happened on Canton this week?
- What is Canton Coin trading at, and where can I buy it?
- Which governance proposals are being voted on now?
- What does Temple do, and why did it choose Canton?
- Show me open engineering jobs in the Canton ecosystem.
- How do I set up my editor to build on Canton?

## Install

**Claude Code**

```
claude plugin marketplace add cantonarmy77-ux/cantonnews-plugin
claude plugin install cantonnews@cantonnews
```

**Any assistant that supports remote MCP servers**

Add a custom connector with this address and no authentication:

```
https://cantonnews.org/mcp
```

This gives you the tools without the skills.

## What is included

| Skill | Use it for |
| --- | --- |
| `canton-briefing` | A daily or weekly recap |
| `canton-research` | Questions about projects, votes, companies and claims |
| `canton-markets` | Canton Coin, tokens and network data |
| `canton-builder` | Developer guides, Daml and jobs |

## About the data

Prices and network figures show when they were observed. Old figures are shown as past values with their date. Market data is information, not investment advice.

The server logs which tools are used, the name of the client app, timing and a one-way hash of the IP address. It does not store the text you type.

## License

The files in this repository are available under the [MIT License](LICENSE). The license does not cover the CantonNews name and logo, or the articles and data the server returns.

[Editorial policy](https://cantonnews.org/editorial-policy) · [Privacy](https://cantonnews.org/privacy) · [Tool reference](https://cantonnews.org/mcp)
