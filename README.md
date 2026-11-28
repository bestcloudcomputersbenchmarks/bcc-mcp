# Best Cloud Computers MCP server

[![AllMCPs Verified](https://allmcps.com/api/badge/best-cloud-computers)](https://allmcps.com/mcp/best-cloud-computers?verify=258e16e4-4c20-4933-8069-17dda739fdd2)

Find a cloud server or VPS for your AI agent, from your AI agent.

This is a hosted, read-only [MCP](https://modelcontextprotocol.io) server for [Best Cloud Computers](https://bestcloudcomputers.com), a comparison of cloud computers, VPS and agent sandboxes for running AI agents.

- **Every price is checked by hand** at the provider's own site, for monthly and 12-month terms, with the date and source.
- **Plans we rented ourselves** come with results from a 24-hour test: CPU score (7-Zip), the processor we actually got, stability over the day, disk and network speed, connection time to the Anthropic, OpenAI and Google APIs, how many popular sites open from the server's address, and blocked mail ports.

Free. No API key. Nothing to install.

## Connect

Server URL (Streamable HTTP, no auth):

```
https://mcp.bestcloudcomputers.com/mcp
```

**Claude Code**

```bash
claude mcp add --transport http bestcloudcomputers https://mcp.bestcloudcomputers.com/mcp
```

**Claude, ChatGPT, Cursor, VS Code and other clients:** add a remote (HTTP) MCP server with the URL above.

**Clients that only run local servers:**

```json
{
  "mcpServers": {
    "bestcloudcomputers": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.bestcloudcomputers.com/mcp"]
    }
  }
}
```

## Tools

| Tool | What it does |
|---|---|
| `find_servers` | Filter plans by vCPU, RAM, disk, budget (monthly or 12-month), part of the world, country, agent (OpenClaw, Hermes Agent, Claude Code), hourly billing and features. Sort by price or tested CPU score. |
| `get_plan` | One plan: prices with notes and sources, regions, and full test results when tested. |
| `get_provider` | One provider: plans, regions, trust grade, and company facts (age, ownership, infrastructure, data loss, breaches, long outages), each with a source. |

## Ask things like

- "Cheapest server in Europe that can run Claude Code, billed hourly."
- "Which tested plan has the fastest CPU under $20 a month?"
- "Did Contabo give the same processor every time you rented Cloud VPS 4?"

## Data

The server answers from the same data files as [bestcloudcomputers.com](https://bestcloudcomputers.com) and updates with every change to the site. How we test: [bestcloudcomputers.com/how-we-test](https://bestcloudcomputers.com/how-we-test/).

This repository holds the listing for the hosted server. The server itself is deployed by Best Cloud Computers; there is nothing to self-host.

## License

MIT for the files in this repository. The data is © Best Cloud Computers; see the site's [terms](https://bestcloudcomputers.com/terms/).
