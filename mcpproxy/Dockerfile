# MCP clients can sign in with OAuth only in MCPProxy's personal edition (its
# "remote sign-in"). Upstream publishes that edition as release archives, not as
# an image (its only image is the distroless server edition, which has no OAuth
# for clients, no shell and no npx or uvx). So the release binary is taken from
# the pinned release, per architecture, and checked against its sha256. Only the
# stage for the build's architecture is fetched. To update: pick the new release,
# put in the new digests (from the release's checksums.txt, and `regctl image
# digest` for the images) and bump `version` in config.yaml.
# TODO: use upstream's image instead once https://github.com/smart-mcp-proxy/mcpproxy-go/issues/2256 is released.
ARG TARGETARCH

FROM scratch AS release-amd64
ADD --checksum=sha256:c9dc970e24988d893236444f789a3775cbcaa139108d5b87825627521e16ff06 https://github.com/smart-mcp-proxy/mcpproxy-go/releases/download/v0.77.0/mcpproxy-0.77.0-linux-amd64.tar.gz /mcpproxy.tar.gz

FROM scratch AS release-arm64
ADD --checksum=sha256:65ca1f6f041a89d53fe4364ad3c656a66c4328d17d14b8758790391588f9bb0a https://github.com/smart-mcp-proxy/mcpproxy-go/releases/download/v0.77.0/mcpproxy-0.77.0-linux-arm64.tar.gz /mcpproxy.tar.gz

FROM release-${TARGETARCH} AS release

# Node.js and uv (npx, uvx) run the MCP servers that start as a local command.
FROM docker.io/library/node:26.15.0-slim@sha256:d1bc497dd8ceb2b022365a924f667bca16d1cfe64079911ede70f426a8346818
COPY --from=ghcr.io/astral-sh/uv:0.13.15@sha256:9e1afff0fa28872489c48436636abdb8b81f1a7cb4ad2052e73cb28b834f0027 /uv /uvx /usr/local/bin/
COPY --from=docker.io/library/caddy:2@sha256:ba5419d52b77fc3e52d78418342ed27f009d9d36dbae790d12a5dfbbde1b4ab7 /usr/bin/caddy /usr/bin/caddy
RUN --mount=type=bind,from=release,target=/release \
    tar -xzf /release/mcpproxy.tar.gz -C /usr/local/bin mcpproxy

# Node's slim image has no CA certificates, so every HTTPS call (upstream MCP
# servers, OAuth endpoints) would fail with "x509: certificate signed by unknown
# authority".
RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates \
    && rm -rf /var/lib/apt/lists/*

# MCPProxy listens on loopback only and Caddy (below) is the app's port.
# - The settings live in the app's /config folder.
# - HEADLESS stops it from trying to open a browser on the host.
# - It is updated through Home Assistant, not by its own update check.
# - The stdio servers it starts get no variables beyond a short allow-list (HOME
#   is one), so HOME is the one place to point npm's and uv's caches and the
#   Python builds uvx downloads at /data: they survive restarts and rebuilds.
ENV MCPPROXY_LISTEN=127.0.0.1:8081 \
    MCPPROXY_DATA_DIR=/config \
    MCPPROXY_DISABLE_AUTO_UPDATE=true \
    HEADLESS=true \
    HOME=/data/home

# MCPProxy decides for every request whether it is local (the administrator) or
# remote (a tunnel's traffic) and, with remote sign-in on, answers remote ones
# only on the OAuth routes and /mcp/oauth/<client>. It looks at the TCP peer, the
# Host header and any proxy header (Forwarded, Via, X-Forwarded-*, X-Real-IP,
# CF-*, ...), so Caddy sorts the traffic first and sets those up:
# - The public name (public_url): forwarded as it came, so it is remote. Except
#   /oauth/callback/*, where the provider of an upstream server sends your
#   browser back after a sign-in: that needs no key and only completes a
#   sign-in you started, so it is passed on as local, without the tunnel's
#   headers.
# - A private address that sent no proxy header: the administrator on your
#   network, passed on as local (the API key is still needed). A tunnel header
#   it did send (CF-*, ...) goes through, so MCPProxy still sees it as remote.
# - Anything else: forwarded as it came, so it is remote or, with remote sign-in
#   off, subject to the API key like the rest.
# Caddy itself adds Via and replaces X-Forwarded-For/Host/Proto, which would
# make everything remote, so those are removed from what is passed on as local.
# TODO: drop the /oauth/callback/* route once https://github.com/smart-mcp-proxy/mcpproxy-go/issues/2255 is fixed and released.
COPY <<'EOF' /etc/caddy/Caddyfile
{
	auto_https off
	admin off
}

:8080 {
	@callback {
		host {$PUBLIC_HOST:public.invalid}
		path /oauth/callback/*
	}
	@admin {
		not host {$PUBLIC_HOST:public.invalid}
		remote_ip private_ranges
		not header Via *
		not header X-Forwarded-For *
		not header X-Forwarded-Host *
		not header X-Forwarded-Proto *
	}
	handle @callback {
		reverse_proxy 127.0.0.1:8081 {
			header_up Host 127.0.0.1:8081
			header_up -Via
			header_up -Forwarded
			header_up -X-Forwarded-*
			header_up -X-Real-IP
			header_up -CF-*
			header_up -True-Client-IP
			header_up -CDN-Loop
		}
	}
	handle @admin {
		reverse_proxy 127.0.0.1:8081 {
			header_up Host 127.0.0.1:8081
			header_up -Via
			header_up -X-Forwarded-For
			header_up -X-Forwarded-Host
			header_up -X-Forwarded-Proto
		}
	}
	handle {
		reverse_proxy 127.0.0.1:8081
	}
}
EOF

# The "callback_base_url" of a server is where its OAuth provider sends your
# browser back, and MCPProxy has only a per-server setting for it. This sets it
# to public_url for every server that has none, as soon as MCPProxy has found
# out that the server signs in with OAuth. A PATCH replaces a server's whole
# OAuth block, so the block is read back and sent whole (the API takes the
# masked client secret it returns as "keep the stored one").
# TODO: remove once https://github.com/smart-mcp-proxy/mcpproxy-go/issues/2253 is fixed and released.
COPY <<'EOF' /callback.js
const fs = require("fs");
const api = "http://127.0.0.1:8081/api/v1";
// What GET adds to a server's oauth block and a PATCH ignores or refuses.
const readOnly = new Set([
  "autodiscovery", "discovery", "registered_client_id", "registered_redirect_uri",
  "has_refresh_token", "token_expires_at", "token_valid", "redirect_port",
]);
const key = () => /"api_key"\s*:\s*"([^"]+)"/.exec(fs.readFileSync("/config/mcp_config.json", "utf8"))[1];
const call = (path, init = {}) =>
  fetch(api + path, { ...init, headers: { "X-API-Key": key(), "Content-Type": "application/json" } });

setInterval(async () => {
  try {
    const { data } = await (await call("/servers")).json();
    for (const s of data.servers) {
      // A new address clears the server's tokens, so a server that is signed in is left alone.
      if (!s.oauth || s.authenticated || s.oauth.callback_base_url) continue;
      const block = Object.fromEntries(Object.entries(s.oauth).filter(([k]) => !readOnly.has(k)));
      const r = await call(`/servers/${encodeURIComponent(s.name)}`, {
        method: "PATCH",
        body: JSON.stringify({ oauth: { ...block, callback_base_url: process.env.PUBLIC_URL } }),
      });
      console.log(`callback address of ${s.name} set to ${process.env.PUBLIC_URL} (${r.status})`);
    }
  } catch {
    // MCPProxy is not up yet.
  }
}, 10000);
EOF

# Export the "env_vars" option as environment variables and the "public_url"
# option as PUBLIC_URL, which turns on sign-in for clients and for servers.
#
# MCPProxy encrypts the OAuth tokens of the upstream servers in /config/config.db
# when it is given a key. The key is made once and kept in /data, which, unlike
# /config, is not shared over Samba or shown in the file editor. A restored
# backup brings both back. The first start also seeds the settings a published
# port needs:
#  - require_mcp_auth: /mcp asks for the API key (which MCPProxy generates and
#    writes to mcp_config.json) instead of answering anyone on the network.
#  - enable_socket off: connections over its Unix socket skip the API key, and
#    the stdio servers run as the same user as MCPProxy, so they could use it.
COPY --chmod=755 <<'EOF' /run.sh
#!/usr/bin/env bash
set -euo pipefail

eval "$(node - <<'JS'
const quote = (v) => `'${v.replaceAll("'", `'\\''`)}'`;
const o = require("/data/options.json");
for (const e of o.env_vars ?? []) console.log(`export ${e.name}=${quote(e.value ?? "")}`);
if (o.public_url) console.log(`export PUBLIC_URL=${quote(o.public_url.replace(/\/+$/, ""))}`);
JS
)"

mkdir -p "$HOME"
key=/data/oauth-token-key
[ -s "$key" ] || (umask 077 && head -c 32 /dev/urandom | base64 > "$key")
export MCPPROXY_OAUTH_TOKEN_ENCRYPTION_KEY_FILE="$key"

[ -e /config/mcp_config.json ] || cat > /config/mcp_config.json <<'JSON'
{
  "require_mcp_auth": true,
  "enable_socket": false
}
JSON

if [ -n "${PUBLIC_URL:-}" ]; then
  [[ $PUBLIC_URL =~ ^https://[^/]+$ ]] || { echo "public_url must be an https address without a path, like https://mcp.example.com" >&2; exit 1; }
  host=${PUBLIC_URL#https://}
  export PUBLIC_HOST=${host%%:*}
  export MCPPROXY_MCP_OAUTH_ENABLED=true \
         MCPPROXY_REMOTE_OAUTH_ENABLED=true \
         MCPPROXY_REMOTE_OAUTH_PUBLIC_ORIGIN="$PUBLIC_URL"
  node /callback.js &
fi

caddy run --config /etc/caddy/Caddyfile --adapter caddyfile &
exec mcpproxy serve
EOF

ENTRYPOINT ["/run.sh"]
