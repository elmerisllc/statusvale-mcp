# Status Vale MCP server

Status Vale hosts status pages for your products, on a statusvale.com address or your own domain, with a JSON API, webhooks, probes and a Terraform provider.

The Status Vale MCP server lets an AI assistant read the public status of any Status Vale page and the documentation without signing in, and, after you sign in, manage your own products, services, incidents, maintenance windows, probes, webhooks and subscribers.

- **Endpoint:** `https://statusvale.com/mcp` (streamable HTTP)
- **Website:** https://statusvale.com
- **Documentation:** https://statusvale.com/docs
- **Sign-in:** OAuth 2.1 with PKCE; dynamic client registration and client ID metadata documents are supported, so most clients connect with only the URL.

Sign in happens in your browser the first time a protected tool is used; the account is created automatically on first sign-in. No password or API token is pasted into the chat.

This repository holds the connection guides, the logo and the registry entry for the server. The server itself runs at the endpoint above.

## What you can do

54 tools in all (8 without signing in).

### Without signing in (8 tools)

- Read the current public status of any Status Vale page by its domain: `read_public_status`.
- Learn what Status Vale is and how to start: `about_statusvale`, `how_to_get_started`, `ways_to_use`.
- Read the documentation: `list_docs`, `get_docs_page`, `search_docs`, `explain_api`.

### After you sign in

- **Products (status pages):** create, read, update and delete; logo, description, website and custom domain records.
- **Services:** add services to a page, group and reorder them, set a status (operational, degraded performance, partial outage, major outage).
- **Incidents:** open an incident, post timeline updates, update the impact and affected services, resolve it.
- **Maintenance:** schedule a maintenance window and move it through its states.
- **Probes:** create and change HTTP probes that check a service automatically, choose check locations, pause and resume.
- **Webhooks:** create signed webhooks, change them, send a test delivery.
- **Subscribers and email:** list, export and delete email subscribers; set up your own email provider and send a test message.
- **Account:** see who the assistant acts for, API tokens, and the entitlements of the account.

Everything a signed-in assistant does is limited to your own account and its limits.

### Try these prompts

- "Is status.example.com showing any open incident?"
- "Create a status page for my site example.com with the services web and api."
- "Report an incident on the web service of example.com and post a first update."

## Connect

### Claude

Open the listing at https://claude.ai/directory/statusvale and choose Connect. To add it by hand, use Add custom connector in your Claude settings and enter `https://statusvale.com/mcp`.

### ChatGPT

In ChatGPT, open Settings, then Connectors, and create a custom connector (on plans that offer custom connectors, developer mode may need to be turned on first). Enter `https://statusvale.com/mcp` as the server URL, choose OAuth for authentication and sign in when asked.

### Claude Code

```bash
claude mcp add --transport http statusvale https://statusvale.com/mcp
```
Then run `/mcp` inside Claude Code (or `claude mcp login statusvale` in your shell) and sign in in the browser. To share the server with a project, add `--scope project`; it is written to `.mcp.json`:

```json
{"mcpServers": {"statusvale": {"type": "http", "url": "https://statusvale.com/mcp"}}}
```

### Cursor (now Grok Build)

Add this to `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "statusvale": { "url": "https://statusvale.com/mcp" }
  }
}
```

Or paste this install link into your browser's address bar:

```
cursor://anysphere.cursor-deeplink/mcp/install?name=statusvale&config=eyJ1cmwiOiJodHRwczovL3N0YXR1c3ZhbGUuY29tL21jcCJ9
```

Open the Cursor (Grok Build) MCP settings and choose to sign in when asked.

### VS Code and GitHub Copilot

Add this to `.vscode/mcp.json` in your workspace, or open **MCP: Open User Configuration** for all workspaces:

```json
{
  "servers": {
    "statusvale": { "type": "http", "url": "https://statusvale.com/mcp" }
  }
}
```

VS Code asks you to sign in the first time a tool is used. The same server works with GitHub Copilot agent mode in VS Code.

### OpenAI Codex

Add this to Codex's `config.toml`:

```toml
[mcp_servers.statusvale]
url = "https://statusvale.com/mcp"
```

Then sign in: `codex mcp login statusvale` (add `--no-browser` on a machine without a browser).

### Windsurf (now Devin Desktop)

Add this to `~/.config/devin/mcp_config.json` (user) or `.devin/mcp_config.json` (project) for Devin Desktop, formerly Windsurf:

```json
{
  "mcpServers": {
    "statusvale": { "url": "https://statusvale.com/mcp" }
  }
}
```

Then run `devin mcp login statusvale`. Older Windsurf versions read `~/.codeium/windsurf/mcp_config.json` and use `"serverUrl"` instead of `"url"`.

### Cline

Open the MCP Servers icon in Cline, choose **Configure**, then the **Remote Servers** tab, and add the server with the transport Streamable HTTP. The equivalent entry in `cline_mcp_settings.json`:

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

Use the **Authorize OAuth** action for the server to sign in. An AI assistant can follow [llms-install.md](llms-install.md) instead.

### Any other MCP client

Use the endpoint `https://statusvale.com/mcp` with the streamable HTTP transport. The server answers a protected call with HTTP 401 and a `WWW-Authenticate` header that points to its protected resource metadata, as the MCP authorization specification describes; a compliant client then discovers the authorization server and signs you in.

## Registry

Published in the official MCP registry as `com.statusvale/statusvale`; the entry is in [server.json](server.json).

## Help and security

See [SUPPORT.md](SUPPORT.md) for help and [SECURITY.md](SECURITY.md) to report a vulnerability.

## License

The text in this repository is under the [MIT License](LICENSE). The Status Vale name and logo are marks of Elmeris LLC and are not covered by that license.
