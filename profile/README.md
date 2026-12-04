# DataPorium

US stock market, economy and housing data for people, code and AI assistants.

DataPorium is a data website, a REST API and a remote MCP server. One API key works for both the API and the MCP server, so the same questions can be answered in a browser, in your code or inside Claude and ChatGPT.

| What | Where |
|---|---|
| Website, with a free Explorer plan | https://dataporium.tech |
| REST API, about 203 endpoints | https://dataporium.tech/api-docs |
| MCP server, 46 tools | https://dataporium.tech/mcp |
| Pricing | https://dataporium.tech/pricing |

## What the data covers

Stocks and company financials, SEC filings, insider activity and short interest. The US economy: inflation by category, jobs, Treasury yields and Federal Reserve decisions. Layoffs, banks, healthcare providers, energy and product recalls. US housing by ZIP code, city, county and state.

Some limits to know before you build on it: ETF, crypto and commodity coverage is thinner than stocks, and a few datasets end at a past date. Each page and API response shows the date of its data.

## Plans

The website has a free Explorer plan. API and MCP access need the Premium plan, $6 a month, with 600 API calls a minute. The pricing page has the current terms.

## Connect an AI assistant

MCP server URL (Streamable HTTP):

```
https://mcp.dataporium.io/mcp
```

Cursor, VS Code and Windsurf (`mcp.json`):

```json
{
  "mcpServers": {
    "dataporium": {
      "url": "https://mcp.dataporium.io/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

Claude Desktop (`claude_desktop_config.json`, using the `mcp-remote` bridge). Claude on the web, desktop and mobile can also add the server under Settings, Connectors, Add custom connector.

```json
{
  "mcpServers": {
    "dataporium": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.dataporium.io/mcp", "--header", "Authorization:${DATAPORIUM_AUTH}"],
      "env": { "DATAPORIUM_AUTH": "Bearer YOUR_API_KEY" }
    }
  }
}
```

Setup guides for Claude, ChatGPT, Claude Code, Cursor, VS Code and Windsurf are at https://dataporium.tech/mcp.

## Repositories

| Repository | What it is |
|---|---|
| [dataporium-mcp](https://github.com/DataPorium/dataporium-mcp) | Setup for the MCP server in each AI app |
| [dataporium-python](https://github.com/DataPorium/dataporium-python) | Python client for the REST API |
| [dataporium-js](https://github.com/DataPorium/dataporium-js) | JavaScript and TypeScript client |
| [financial-data-api](https://github.com/DataPorium/financial-data-api) | API examples in curl, JavaScript, Python, R, Google Sheets and Excel |
| [stock-market-data-api](https://github.com/DataPorium/stock-market-data-api) | Stock market API examples in Python and curl |
| [company-financials-api](https://github.com/DataPorium/company-financials-api) | Company financials API examples |
| [us-economic-data-api](https://github.com/DataPorium/us-economic-data-api) | US economic data API examples |
| [real-estate-data-api](https://github.com/DataPorium/real-estate-data-api) | US real estate API examples |
| [layoffs-tracker](https://github.com/DataPorium/layoffs-tracker) | Track US layoffs and export to CSV |
| [yield-curve-inversion-tracker](https://github.com/DataPorium/yield-curve-inversion-tracker) | Treasury yield curve spreads and inversions |

Contact: info@dataporium.tech. Follow us on [X](https://x.com/Dataporium_News) and [LinkedIn](https://www.linkedin.com/company/104391161).
