## 0.77.0.1

- First release: MCPProxy 0.77.0 with Node.js and uv for MCP servers that start as a local command, and the web UI on port 8080.
- Set the new **Public URL** option to sign MCP clients in with OAuth, from anywhere, and to give servers that sign in with OAuth their callback address in one place.
- OAuth tokens of the servers you sign in to are encrypted in the config folder with a key made on first start and kept in `/data`.
- The first start turns on the API key for `/mcp` (`require_mcp_auth`) and turns off the Unix socket, which skips the key.
