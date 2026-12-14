# MCPProxy

One MCP endpoint for all your MCP servers. Your AI clients connect to MCPProxy once. It finds the right tool for each request instead of listing hundreds, and holds new servers and changed tools in quarantine until you approve them.

- Runs the pinned release of [MCPProxy](https://github.com/smart-mcp-proxy/mcpproxy-go), with Node.js (`npx`) and uv (`uvx`) for MCP servers that start as a local command.
- Settings, the server list, activity history and OAuth sign-ins are in the app's config folder, which is included in backups.
- Reachable from other apps at `http://72547810-mcpproxy:8080`.

## Open the web UI

Use **Open web UI** on the app page. On first start MCPProxy generates an API key and writes it to `mcp_config.json` in the app's config folder (the `api_key` field). The UI asks for it once: open it as `http://<your Home Assistant>:8080/ui/?apikey=<key>` and the browser remembers it.

There is no sidebar panel. The web UI loads its scripts and calls its API from the root of the host and refuses to be framed, so it can't run under Home Assistant's ingress path, even with the `X-Forwarded-Prefix` header Home Assistant sends: MCPProxy ignores it (tracked at https://github.com/smart-mcp-proxy/mcpproxy-go/issues/2254).

## Connect an MCP client

On your network, point the client at `http://<your Home Assistant>:8080/mcp` and send the API key in an `X-API-Key` header. `/mcp` refuses requests without it. Rather than giving every client the admin key, create an [agent token](https://docs.mcpproxy.app/features/agent-tokens) per client: it is revocable and limited to the servers and permissions you choose.

### Sign in with OAuth

Clients that support MCP's OAuth sign-in (Claude Code, Codex, claude.ai, ChatGPT) can connect without a key, from anywhere. This needs a public HTTPS address for the app.

1. Point a reverse proxy or tunnel at the app's port 8080 and keep the public hostname in the `Host` header. With Cloudflare Tunnel that is a hostname whose service is `http://<your Home Assistant>:8080`, with no `httpHostHeader`.
2. Set the **Public URL** option to that address, for example `https://mcp.example.com`, and restart the app.
3. In the web UI, open **Profiles** and allow remote connections on the profile the client may use (a read-only one is a good start). Under **Clients**, **Remote**, add a remote client bound to that profile. Tick **Desktop app** for Claude Code and Codex, and leave it off for claude.ai and ChatGPT.
4. Add `https://mcp.example.com/mcp/oauth/<client id>` to the client, for example `claude mcp add --transport http mcpproxy https://mcp.example.com/mcp/oauth/claude-code`, and start its sign-in.
5. The browser opens a page that shows a code. Type that code into the pending request under **Clients**, **Remote** in the web UI, on your own network, and approve it.

Nobody can approve a sign-in from the public address: it only shows the code, and the web UI, the API and `/mcp` answer `404` there. A signed-in client sees only the tools of its profile, not the settings. Logins last 90 days; revoke one under **Clients**, **Remote**.

On your network, the web UI and `/mcp` work as before. A request that carries a proxy or tunnel header (`X-Forwarded-For`, `CF-Ray` and the like), or that comes from a public address, is treated like the public one, so put a reverse proxy in front of the public address only.

## Sign in to servers with OAuth

MCP servers that use OAuth (Linear, GitHub, Atlassian and others) need no client ID or secret from you. MCPProxy finds the authorization server, registers itself, signs in with PKCE and renews the tokens on its own. Start a sign-in with **Log in** on the server's page.

When you finish, the provider sends your browser back to MCPProxy at `<Public URL>/oauth/callback/<server>`. MCPProxy only has a per-server setting for that address (`oauth.callback_base_url`), so the app sets it for you, to the Public URL, a few seconds after MCPProxy finds that a server needs a sign-in. That includes servers you configured with your own client ID, secret or scopes, which keep those settings. A server that is already signed in is left alone, since a new address signs it out. The callback path needs no API key and only completes a sign-in you started.

If you register your own client with a provider, use `<Public URL>/oauth/callback/<server>` as its redirect URI. Without a Public URL the address stays unset, and you set it per server.

The tokens are encrypted in `config.db` (AES-256-GCM). The key is made on first start and kept in `/data`, outside the config folder, so someone who copies `config.db` from the file editor or a Samba share can't read them. A full Home Assistant backup holds both, and a server you run from a local command runs as the same user as MCPProxy and could read the key. If the config folder is restored without `/data`, sign in to those servers again.

## Servers that run a local command

`npx` and `uvx` servers start inside the app with no Docker isolation, as the same user as MCPProxy, so they can read the config folder and the API key. Add only servers you trust. New servers start in quarantine until you approve them in the UI. Their downloads (npm packages, Python builds) are kept under `/data/home` and survive restarts and rebuilds. For the same reason, the Unix socket that skips the API key is turned off.

## Options

- **Public URL**: the HTTPS address, with no path, where your reverse proxy or tunnel reaches port 8080. It turns on OAuth sign-in for clients and sets the callback address of servers that sign in with OAuth (see above).
- **Environment variables**: extra variables for MCPProxy, for example `MCPPROXY_AUDIT_LOG_ENABLED`, or a secret that a server refers to as `${env:NAME}`. See the [upstream list](https://docs.mcpproxy.app/configuration/environment-variables). Servers that start as a local command only get a short allow-list of variables, not these.
