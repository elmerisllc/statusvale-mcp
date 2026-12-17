# Install the Status Vale MCP server (instructions for an AI assistant)

You are asked to connect the Status Vale MCP server. It is a remote server: there is nothing to clone, build or run locally. You only register its URL with the MCP client you run in, and the person signs in once in a browser.

## Facts

- Server name to use: `statusvale`
- URL: `https://statusvale.com/mcp`
- Transport: streamable HTTP (not SSE, not stdio)
- Authentication: OAuth 2.1 with PKCE. The client registers itself (dynamic client registration or a client ID metadata document). No API key, no environment variable and no token is needed.
- Documentation: https://statusvale.com/docs

## Steps

1. Do not ask the person for a password, token or API key; none is used. Never write a secret into a configuration file.
2. Add the server to your client's MCP configuration with the server name `statusvale` and the URL `https://statusvale.com/mcp`.
   - Cline: edit `cline_mcp_settings.json` (MCP Servers icon, Configure, Remote Servers) and add exactly this entry, keeping the other servers:

```json
{
  "mcpServers": {
    "statusvale": {
      "type": "streamableHttp",
      "url": "https://statusvale.com/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

   - Other clients: the same entry in their own format is in [README.md](README.md) (Claude Code, Cursor, VS Code, Codex, Windsurf).
3. The `type` must be `streamableHttp` (Cline) or `http` (Claude Code, VS Code). A missing type may be read as the older SSE transport, which this server does not use.
4. Tell the person that the first call to a protected tool opens a browser window for sign-in, and ask them to complete it. Use the client's own sign-in action (in Cline, Authorize OAuth for the server).
5. Check the connection with a tool that needs no sign-in: call `about_statusvale`. It returns a short description of Status Vale. Then call `list_docs` to see the documentation topics.
6. After sign-in, call `whoami`: it shows which account the assistant acts for.

## If something fails

- HTTP 401 on a protected tool before sign-in is expected; it starts the sign-in.
- If the client reports that it cannot register itself, check that it supports OAuth for remote HTTP servers; update the client.
- If sign-in loops, remove the server entry, add it again and sign in once more.
- Do not retry in a loop; report the exact error text to the person.

## What the server offers

The Status Vale MCP server lets an AI assistant read the public status of any Status Vale page and the documentation without signing in, and, after you sign in, manage your own products, services, incidents, maintenance windows, probes, webhooks and subscribers.

Tools that need no sign-in:

- Read the current public status of any Status Vale page by its domain: `read_public_status`.
- Learn what Status Vale is and how to start: `about_statusvale`, `how_to_get_started`, `ways_to_use`.
- Read the documentation: `list_docs`, `get_docs_page`, `search_docs`, `explain_api`.
