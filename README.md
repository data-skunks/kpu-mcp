# KeywordsPeopleUse MCP Server

A [Model Context Protocol](https://modelcontextprotocol.io) server that lets AI assistants such as Claude, Cursor and ChatGPT run live keyword research with [KeywordsPeopleUse](https://keywordspeopleuse.com). Ask your assistant "what questions do people ask about cold brew coffee?" and it fetches the real data.

## Tools

| Tool | What it returns |
|---|---|
| `people-also-ask` | Questions from Google's "People also ask" boxes for a query |
| `google-autocomplete` | Google Autocomplete suggestions for a query |
| `forums` | Questions people post about a topic on Reddit and Quora |
| `semantic-keywords` | Semantically related keywords for a query |
| `account-status` | Your plan, searches left this period, renewal date and extra credits. Uses no credit |
| `search-history` | Your past searches, newest first, with the ID of each saved result. Filter by topic text or search type. Uses no credit |
| `saved-search-results` | The saved results of one past search, by ID, as a list or as CSV with every stored column. Uses no credit |

Every search tool takes a query (`q`), a two-letter language code (`hl`, default `en`) and a two-letter country code (`gl`, default `us`). All tools are read-only.

`people-also-ask` also takes an optional `city` name (for example `Manchester` with `gl` set to `gb`) for city-level results. About 60,000 cities are available. If a name is shared by several places (Portland, Springfield) the tool asks which one, and takes the region with the name, for example `Portland, Oregon`. A city that is not available returns the closest available names. Neither uses a credit.

Search history covers searches run on the website, through the API and through this server, as far back as the account's plan keeps history.

## Account and credits

Create an account at [keywordspeopleuse.com](https://keywordspeopleuse.com). No card is needed: every new account includes **15 free search credits** that work through the MCP server. Each search uses one credit. Paid plans include a monthly allowance; see [pricing](https://keywordspeopleuse.com/pricing).

## Remote server (recommended)

There is nothing to install. The hosted server is at:

```
https://mcp.keywordspeopleuse.com/mcp
```

It supports two ways to authenticate.

### Sign in with OAuth

Add the address above as a remote MCP server (in Claude: Settings > Connectors > Add custom connector). A KeywordsPeopleUse page opens; log in or create a free account and click **Connect**. The server supports OAuth 2.1 with PKCE, dynamic client registration and client ID metadata documents.

### Claude Code, Codex and other coding tools

Coding assistants connect from the terminal. Each opens a browser window for the same KeywordsPeopleUse sign-in.

**Claude Code**

```bash
claude mcp add --transport http keywordspeopleuse https://mcp.keywordspeopleuse.com/mcp
```

Then start Claude Code, run `/mcp`, choose **keywordspeopleuse** and select **Authenticate**.

**Codex**

```bash
codex mcp add keywordspeopleuse --url https://mcp.keywordspeopleuse.com/mcp
codex mcp login keywordspeopleuse
```

**Cursor and other editors**

Add the server to the editor's MCP settings file (for Cursor, `~/.cursor/mcp.json`), then sign in when prompted:

```json
{
  "mcpServers": {
    "keywordspeopleuse": {
      "url": "https://mcp.keywordspeopleuse.com/mcp"
    }
  }
}
```

To use an API key instead of signing in, for example on a machine with no browser, pass it as a header. In Claude Code:

```bash
claude mcp add --transport http keywordspeopleuse https://mcp.keywordspeopleuse.com/mcp --header "Authorization: YOUR_API_KEY"
```

In Codex, put the key in an environment variable and name it:

```bash
export KPU_API_KEY=YOUR_API_KEY
codex mcp add keywordspeopleuse --url https://mcp.keywordspeopleuse.com/mcp --bearer-token-env-var KPU_API_KEY
```

### API key

For clients configured with a file. Get your key from [Settings](https://keywordspeopleuse.com/settings) under **API access** > **Show key**, and send it in the `Authorization` header to either endpoint:

- Streamable HTTP: `https://mcp.keywordspeopleuse.com/mcp`
- SSE: `https://mcp.keywordspeopleuse.com/sse`

Claude Desktop config file (Settings > Developer > Edit Config). This uses the [mcp-remote](https://www.npmjs.com/package/mcp-remote) proxy, so you need [Node.js](https://nodejs.org/) installed:

```json
{
  "mcpServers": {
    "keywordspeopleuse": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://mcp.keywordspeopleuse.com/sse",
        "--header",
        "Authorization:YOUR_API_KEY"
      ]
    }
  }
}
```

Cursor and other clients that support remote servers with headers:

```json
{
  "mcpServers": {
    "keywordspeopleuse": {
      "url": "https://mcp.keywordspeopleuse.com/mcp",
      "headers": {
        "Authorization": "YOUR_API_KEY"
      }
    }
  }
}
```

The earlier address, `mcp-keywordspeopleuse.com`, keeps working for API-key connections.

## Running locally (stdio)

```bash
git clone https://github.com/data-skunks/kpu-mcp.git
cd kpu-mcp
npm install
```

Create a `.env` file in the project folder containing your key:

```
KPU_API_KEY=sk_01234567890123456789012345678901
```

Then point your client at `index.js`:

```json
{
  "mcpServers": {
    "keywordspeopleuse": {
      "command": "node",
      "args": ["/ABSOLUTE/PATH/TO/kpu-mcp/index.js"]
    }
  }
}
```

On Windows use a path such as `C:/PATH/TO/kpu-mcp/index.js`.

## Limits

- 5 requests a minute and 1,000 a day per account.
- Searches run through the MCP server appear in your KeywordsPeopleUse search history.

## Help

- [MCP server guide](https://help.keywordspeopleuse.com/features/mcp-server/)
- [API guide](https://help.keywordspeopleuse.com/knowledge-base/api/)
- Email [team@keywordspeopleuse.com](mailto:team@keywordspeopleuse.com)

## Try it on Glama

[![data-skunks/kpu-mcp MCP server](https://glama.ai/mcp/servers/data-skunks/kpu-mcp/badges/score.svg)](https://glama.ai/mcp/servers/data-skunks/kpu-mcp)

The server is listed on [Glama](https://glama.ai/mcp/servers/data-skunks/kpu-mcp), where you can browse its tools, check its quality score and test it online with [MCP Inspector](https://glama.ai/mcp/inspector) before installing anything.

## Privacy

The server forwards your query, language and country to the KeywordsPeopleUse API along with your API key, and returns the results. It does not read or store anything else from your conversation. See the [privacy policy](https://keywordspeopleuse.com/privacy).

## Licence

[MIT](LICENSE)
