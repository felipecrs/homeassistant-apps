# Upstream's release image, pinned by digest so builds are reproducible. To
# update: pick the new tag and digest and bump `version` in config.yaml.
FROM docker.io/mrcreativ3001/moonlight-web-stream:v3.0.2@sha256:773cc954a2eb0129dbb98dece5dfc62e39cc064db5419e3e967f612a74fe4756

# Upstream runs as an unprivileged user, which can't write the app's /data.
USER root

# curl and jq read the panel's address from the Supervisor and the options.
RUN apt-get update \
    && apt-get install -y --no-install-recommends curl jq \
    && rm -rf /var/lib/apt/lists/*

COPY --from=docker.io/library/caddy:2@sha256:4851e54a46b206517c574821bb5cc67f170d2156041e9fbc4c9193b45e84a75b /usr/bin/caddy /usr/bin/caddy

# Moonlight Web reads server/config.json and server/data.json and serves static/,
# all relative to its working folder. Upstream's server/ is an anonymous volume,
# lost on every rebuild, so run from /app, where server/ is the app's /data.
RUN mkdir /app && ln -s /moonlight-web/static /app/static && ln -s /data /app/server
WORKDIR /app

# Only Caddy (below) can reach Moonlight Web. Users are the Home Assistant users
# the Supervisor names in X-Remote-User-Name, created on their first visit. The
# Supervisor drops that header when a client sends it, and Caddy only takes
# requests from the Supervisor, so it can't be forged. One WebRTC port per
# stream, three streams at a time.
ENV BIND_ADDRESS=127.0.0.1:40081 \
    FORWARDED_HEADER=X-Remote-User-Name \
    WEBRTC_PORT_RANGE=40000:40002

# The Supervisor strips the panel's address (/api/hassio_ingress/<token>) from
# the path, while Moonlight Web serves under it and builds every link, cookie
# and WebRTC address from it, so Caddy puts it back. On the host network the
# Supervisor (172.30.32.2) reaches the app at the hassio network's gateway,
# 172.30.32.1, which the rest of the network can't reach.
COPY <<'EOF' /etc/caddy/Caddyfile
{
	auto_https off
	admin off
}

:40080 {
	bind 172.30.32.1
	@outside not remote_ip 172.30.32.2
	respond @outside 403
	rewrite * {$PATH_PREFIX}{uri}
	reverse_proxy 127.0.0.1:40081 {
		# Home Assistant compresses streamed JSON on its way to the browser, which
		# holds back each NDJSON line (the pairing PIN) until the stream ends. It
		# leaves text/event-stream alone, and the panel reads the body as a raw
		# stream whatever its type, so relabel it.
		# TODO: remove once Home Assistant stops compressing application/x-ndjson
		# too, as https://github.com/home-assistant/core/pull/160704 did for
		# text/event-stream.
		header_down Content-Type application/x-ndjson text/event-stream
	}
}
EOF

COPY --chmod=755 <<'EOF' /run.sh
#!/usr/bin/env bash
set -euo pipefail

# Export the "env_vars" option as environment variables.
eval "$(jq -r '.env_vars[] | "export \(.name)=\(.value // "" | @sh)"' /data/options.json)"

# The panel's address stays the same across restarts. Supervisor 2026.12.0
# answers 404 on /apps/self/info, so this uses the /addons route.
PATH_PREFIX="$(curl -fsS -H "Authorization: Bearer ${SUPERVISOR_TOKEN}" http://supervisor/addons/self/info | jq -er .data.ingress_entry)"
export PATH_PREFIX

caddy run --config /etc/caddy/Caddyfile --adapter caddyfile &
exec /moonlight-web/web-server
EOF

ENTRYPOINT ["/run.sh"]
