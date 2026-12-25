# Upstream's development version with four fixes that are not in a release yet,
# built from https://github.com/felipecrs/nightingale/tree/home. Its setup
# downloads ffmpeg, uv, Python, PyTorch, WhisperX and Demucs into /data.
# TODO: go back to razzaru/nightingale once a release includes all of
# https://github.com/rzru/nightingale/pull/227 (titles from video tags),
# https://github.com/rzru/nightingale/pull/228 (no timeout on long songs),
# https://github.com/rzru/nightingale/pull/229 (CUDA out of memory) and
# https://github.com/rzru/nightingale/pull/230 (OpenVINO), and put aarch64
# back in config.yaml.
FROM ghcr.io/felipecrs/nightingale:sha-b7fdeb6@sha256:42a058dac44be7fd90642a59cb01cbeaff29e55a13d2bf602aa4e6173e02dab3

# curl and jq ask the Supervisor for the address the phone QR code should show
# (curl also copies the web client out below).
USER root
RUN apt-get update \
    && apt-get install -y --no-install-recommends curl jq \
    && rm -rf /var/lib/apt/lists/*
COPY --from=docker.io/library/caddy:2@sha256:ba5419d52b77fc3e52d78418342ed27f009d9d36dbae790d12a5dfbbde1b4ab7 /usr/bin/caddy /usr/bin/caddy

# Home Assistant's sidebar serves the app under /api/hassio_ingress/<token>/,
# but upstream's web client, which is built into the server binary, asks for
# everything from the root of the host. Copy it out of the binary and make those
# addresses relative: the client then finds the panel's path from the address of
# its own script, and Caddy serves this copy. Each count makes the build fail
# when upstream changes that code.
# TODO: remove once upstream can be served under a base path (no issue for it
# yet in https://github.com/rzru/nightingale/issues).
RUN <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

NIGHTINGALE_BIND=127.0.0.1:8081 NIGHTINGALE_DATA_PATH=/tmp/data HOME=/tmp/data \
  NIGHTINGALE_LIBRARY_PATH= nightingale &
server=$!
mkdir -p /opt/web/assets
cd /opt/web
get() {
  curl -fsS --retry 30 --retry-delay 1 --retry-connrefused -o "$2" "http://127.0.0.1:8081/$1"
}
assets() { grep -ohE '/assets/[A-Za-z0-9_.-]+' "$@" | cut -c2- | sort -u; }
get "" index.html
get favicon.png favicon.png
get apple-touch-icon.png apple-touch-icon.png
for file in $(assets index.html); do get "$file" "$file"; done
for file in $(assets assets/*.js assets/*.css); do get "$file" "$file"; done
kill "$server"
wait "$server" || true
rm -rf /tmp/data
# The server answers a missing file with index.html.
for file in *.png assets/*; do
  if cmp -s "$file" index.html; then echo "not served: $file"; exit 1; fi
done

# replace FILE COUNT FROM TO: FROM must be there exactly COUNT times.
replace() {
  COUNT=$2 FROM=$3 TO=$4 perl -0777 -pi -e '
    my $n = () = /\Q$ENV{FROM}\E/g;
    die "upstream changed: $ENV{FROM} is there $n times, not $ENV{COUNT}\n" if $n != $ENV{COUNT};
    s/\Q$ENV{FROM}\E/$ENV{TO}/g' "$1"
}
js=$(echo assets/index-*.js)
replace index.html 4 '="/' '="./'
replace assets/index-*.css 1 'url(/assets/' 'url(./'
replace "$js" 7 '`/api/' '`${__base}/api/'
replace "$js" 3 '`/assets/' '`${__base}/assets/'
replace "$js" 1 '//${window.location.host}/ws`' '//${window.location.host}${__base}/ws`'
# The two routers, the second-screen window and the two checks of the path. The
# routers keep the trailing slash: Home Assistant answers 404 without it.
replace "$js" 2 '(Jr,{children:' '(Jr,{basename:__base+`/`,children:'
replace "$js" 1 '=`/playback?session=1`' '=__base+`/playback?session=1`'
replace "$js" 1 '===`/q`' '===__base+`/q`'
replace "$js" 1 'window.location.pathname===`/playback`' 'window.location.pathname===__base+`/playback`'
if grep -qF 'const __base=' "$js"; then echo "__base is taken"; exit 1; fi
{ printf '%s\n' 'const __base=new URL(`..`,import.meta.url).pathname.replace(/\/$/,``);'; cat "$js"; } > /tmp/js
cat /tmp/js > "$js"
rm /tmp/js
EOF

# Caddy is in front: the adapted web client, and upstream's API behind it on
# loopback.
COPY <<'EOF' /etc/caddy/Caddyfile
{
	auto_https off
	admin off
	persist_config off
	log {
		level WARN
	}
}

(nightingale) {
	# The phone queue QR code may only show the mapped phone port
	# (NIGHTINGALE_REMOTE_URL, which wins over this). Without one, answer the
	# server as if the browser were on loopback, so the app says there is no
	# address instead of showing a QR code that leads here.
	handle /api/remote {
		reverse_proxy 127.0.0.1:8081 {
			header_up Host 127.0.0.1
			header_up -X-Forwarded-*
		}
	}
	@server path /api/* /media/* /ws
	handle @server {
		reverse_proxy 127.0.0.1:8081
	}
	handle {
		root * /opt/web
		# The files keep upstream's names while their content is ours.
		header Cache-Control no-cache
		try_files {path} /index.html
		file_server
	}
}

# Home Assistant's sidebar. Only the Supervisor may connect: the app has no
# login of its own.
:8099 {
	@outside not remote_ip 172.30.32.2
	route {
		respond @outside 403
		import nightingale
	}
}

# An optional port for the whole app, without a login. Until one is mapped, other
# apps can't reach it either.
:8082 {
	bind {$APP_BIND:127.0.0.1}
	# Any web page can send a plain POST to a home address, and upstream runs
	# commands such as clear_all from one. The app's own pages send JSON, which a
	# browser does not let another site send. Uploads check their origin upstream.
	@forged {
		path /api/cmd/*
		not header Content-Type application/json
	}
	route {
		respond @forged 415
		import nightingale
	}
}

# An optional port, for the phone song queue. Until one is mapped, other apps
# can't reach it either. It serves only the queue page, the commands upstream's
# remote_router allows (REMOTE_COMMANDS) and cover images, as that router does:
# https://github.com/felipecrs/nightingale/tree/b7fdeb6/client/src-server/src
:8080 {
	bind {$PHONE_BIND:127.0.0.1}
	# Matched on the whole decoded path, so nothing else can hide in it.
	@command {
		method POST
		vars_regexp {http.request.uri.path} ^/api/cmd/(load_playback_queue|add_playback_queue_entry|move_playback_queue_entry|remove_playback_queue_entry|clear_playback_queue|load_songs|load_profiles|load_interface_language|load_remote_microphones|load_playback_status|load_playback_progress|load_playback_options|request_playback_command|request_playback_control|request_queue_playback)$
	}
	# Exactly one query parameter, naming an image in the songs cache or the
	# library. An expression, because vars_regexp lines are OR'ed, not AND'ed.
	@cover {
		method GET HEAD
		expression `{http.request.uri.path} == "/api/asset" && {http.request.uri.query}.matches("^path=[^&;]+$") && {http.request.uri.query.path}.matches("(?i)^/(data/cache|media/karaoke-cache|media/karaoke)/.+[.](jpg|jpeg|png|webp)$") && !{http.request.uri.query.path}.matches("(^|/)[.][.](/|$)")`
	}
	@page {
		method GET HEAD
		vars_regexp {http.request.uri.path} ^/(q/?|assets/[A-Za-z0-9_.-]+|favicon\.png|apple-touch-icon\.png)$
	}
	route {
		redir / /q
		reverse_proxy @command 127.0.0.1:8081
		reverse_proxy @cover 127.0.0.1:8081
		reverse_proxy /ws 127.0.0.1:8081
		handle @page {
			root * /opt/web
			header Cache-Control no-cache
			try_files {path} /index.html
			file_server
		}
		respond 403
	}
}
EOF

# - Songs come from the karaoke folder of Home Assistant's media.
# - Upstream installs PyTorch from PyPI, which on Linux is the CUDA build with
#   gigabytes of NVIDIA libraries. This app uses no GPU, so take the CPU build
#   (upstream installs with `uv pip`, which reads this).
# - Don't keep the 0.7 GB of downloads uv caches during the setup.
ENV NIGHTINGALE_BIND=127.0.0.1:8081 \
    NIGHTINGALE_LIBRARY_PATH=/media/karaoke \
    UV_TORCH_BACKEND=cpu \
    UV_NO_CACHE=1

COPY --chmod=755 <<'EOF' /run.sh
#!/usr/bin/env bash
set -euo pipefail

# The analyses live in Home Assistant's media, so ones made on a faster computer
# can be copied there, and they stay out of backups. A link, because the setup
# wizard resets the cache folder in Nightingale's settings.
cache=/media/karaoke-cache
mkdir -p "$NIGHTINGALE_LIBRARY_PATH" "$cache"
if [[ -d /data/cache && ! -L /data/cache ]]; then
  cp -a /data/cache/. "$cache"
  rm -rf /data/cache
fi
ln -sfn "$cache" /data/cache

# Upstream runs as its own user, but the app's data folder belongs to root, and
# so does whatever is copied into the cache.
find /data "$cache" ! -user nightingale -exec chown -h nightingale: {} +

# The phone queue QR code needs the address of the Home Assistant host. From
# inside the app, Nightingale only knows the container's. The Supervisor socket
# is root's, so the web server, which has no login, can't use it.
supervisor() { curl -fsS -m 10 --unix-socket "$SUPERVISOR_SOCKET" "http://supervisor$1"; }
ip=$(supervisor /network/info | jq -er 'first(.data.interfaces[] | select(.primary)).ipv4.address[0] | split("/")[0]') || ip=
info=$(supervisor /addons/self/info) || info=
# The host port mapped to a port of the app, or nothing.
mapped() { jq -r --arg port "$1/tcp" '.data.network[$port] // empty' <<<"$info"; }
port=$(mapped 8080) || port=
export PHONE_BIND=127.0.0.1 APP_BIND=127.0.0.1
if [[ $port ]]; then
  PHONE_BIND=0.0.0.0
  if [[ $ip ]]; then
    export NIGHTINGALE_REMOTE_URL="http://$ip:$port"
  fi
fi
if [[ $(mapped 8082) ]]; then
  APP_BIND=0.0.0.0
fi

run_as=(setpriv --reuid=nightingale --regid=nightingale --init-groups)
# Caddy keeps nothing: don't let it write into the app's data.
XDG_CONFIG_HOME=/tmp XDG_DATA_HOME=/tmp "${run_as[@]}" \
  caddy run --config /etc/caddy/Caddyfile --adapter caddyfile &
# No nice: apps already get equal CPU shares, so song analysis can't starve
# Home Assistant or other apps, and nice only ranks processes within one app.
exec "${run_as[@]}" nightingale
EOF

ENTRYPOINT ["/run.sh"]
