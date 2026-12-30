# CantonNews plugin

Ask your AI assistant about the Canton Network and get answers with sources and dates. The plugin connects it to [CantonNews](https://cantonnews.org) and adds four skills. It is free, read-only and needs no account or API key.

## Try asking

- What happened on Canton this week?
- What is Canton Coin trading at, and how has it moved this month?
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

Prices and network figures show when they were observed. Old figures are shown as past values with their date. Market data comes from CoinGecko, CCTools and CantonCap, and is information, not investment advice. The plugin cannot trade, sign or move funds.

## What it runs, sends and stores

The plugin runs no code on your computer. It contains four skills and the address of one server, `https://cantonnews.org/mcp`.

- **Sent to CantonNews:** the arguments of each tool call, such as a search phrase or a project name. CantonNews does not receive the rest of your conversation.
- **Sent to Google:** search phrases may go to the Google Gemini API, which converts them to numbers so that search can match by meaning.
- **Stored:** the tool used, the options chosen, the name of the client app, timing, errors and a one-way hash of the IP address that changes every day. The log does not keep the text you type.

## If something does not work

- **No tools appear:** check that the CantonNews connector is turned on, then start a new conversation.
- **A price or token figure is unavailable:** the outside data source is not responding or has no current value. Try again later, or see the page linked in the answer.
- **Too many requests:** wait a minute and try again.
- **Something looks wrong:** [contact CantonNews](https://cantonnews.org/contact) with the question you asked and the date.

## License

The files in this repository are available under the [MIT License](LICENSE). The license does not cover the CantonNews name and logo, or the articles and data the server returns.

[Editorial policy](https://cantonnews.org/editorial-policy) · [Privacy](https://cantonnews.org/privacy) · [Tool reference](https://cantonnews.org/mcp)
