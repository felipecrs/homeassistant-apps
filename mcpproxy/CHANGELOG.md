## 0.77.0.2

- The callback address from the Public URL now also goes to servers you configured with your own client ID, secret or scopes, which were skipped before. Their settings are kept. A server that is already signed in is left alone, because a new address signs it out.

## 0.77.0.1

- First release: MCPProxy 0.77.0 with Node.js and uv for MCP servers that start as a local command, and the web UI on port 8080.
- Set the new **Public URL** option to sign MCP clients in with OAuth, from anywhere, and to give servers that sign in with OAuth their callback address in one place.
- OAuth tokens of the servers you sign in to are encrypted in the config folder with a key made on first start and kept in `/data`.
- The first start turns on the API key for `/mcp` (`require_mcp_auth`) and turns off the Unix socket, which skips the key.
