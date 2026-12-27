# Upstream's development version with fixes that are not in a release yet,
# built from https://github.com/felipecrs/nightingale/tree/home. Its setup
# downloads ffmpeg, uv, Python, PyTorch, WhisperX and Demucs into /data.
# TODO: go back to razzaru/nightingale once a release includes all of
# https://github.com/rzru/nightingale/pull/227 (titles from video tags),
# https://github.com/rzru/nightingale/pull/228 (no timeout on long songs),
# https://github.com/rzru/nightingale/pull/229 (CUDA out of memory),
# https://github.com/rzru/nightingale/pull/230 (OpenVINO),
# https://github.com/rzru/nightingale/pull/232 (folder settings in save_config),
# https://github.com/rzru/nightingale/pull/234 (no Whisper prompt in lyrics),
# https://github.com/rzru/nightingale/pull/235 (cover art for video thumbnails),
# https://github.com/rzru/nightingale/pull/237 (line-timed lyrics), the
# microphone menu fixes (https://github.com/felipecrs/nightingale/commit/0df7482
# and https://github.com/felipecrs/nightingale/commit/3bdd268) and the mic
# monitor, latency per mic and scoring timing
# (https://github.com/felipecrs/nightingale/commit/f7df594), which have no
# upstream pull request yet, and put aarch64 back in config.yaml.
FROM ghcr.io/felipecrs/nightingale:sha-53dea1a@sha256:676f767a4f1e541773669b7a2a9b8782a5aaffda0fbc86e144059a6c995ad63b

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

NIGHTINGALE_BIND=127.0.0.1:8081 NIGHTINGALE_DATA_PATH= HOME=/tmp/data \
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
# Port 8080 refuses two commands by name, so fail when upstream renames them.
# It rejects these arguments before anything runs. Never send trigger_setup an
# empty body: that starts the setup. With a fixed data folder it ignores its
# arguments and starts too, so this server has none (NIGHTINGALE_DATA_PATH=).
for check in 'add_plugin {}' 'trigger_setup {"cachePaths":1}'; do
  code=$(curl -sS -o /dev/null -w '%{http_code}' -H 'Content-Type: application/json' \
    -d "${check#* }" "http://127.0.0.1:8081/api/cmd/${check%% *}")
  [[ $code == 400 ]] || { echo "upstream changed: ${check%% *} answered $code"; exit 1; }
done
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
# Before the client's script, so it is in place when the first song loads.
replace index.html 1 '<script type="module" ' '<script type="module" src="./assets/mp3-fallback.js"></script><script type="module" '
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

# In BrowserPS5, a web browser for the PlayStation 5, a song loads forever:
# decodeAudioData never settles, because its WebKit has no GStreamer gio plugin.
# The script probes for that once per page, and only there decodes the MP3 stems
# with minimp3 (CC0, https://github.com/lieff/minimp3), built to WebAssembly by
# minimp3-wasm (Apache-2.0, https://github.com/bashi/minimp3-wasm).
# TODO: remove both files and their line in index.html once BrowserPS5
# (https://github.com/ramalhoboss/BrowserPS5) ships that plugin.
ADD --checksum=sha256:3fea18c86778b24306c9f184cba41df3c7dd0ab8e49e70416ba21ae6e696e55c --chmod=644 \
    https://cdn.jsdelivr.net/npm/minimp3-wasm@0.1.0/dist/decoder.opt.wasm /opt/web/assets/mp3-decoder.wasm
COPY <<'EOF' /opt/web/assets/mp3-fallback.js
const proto = BaseAudioContext.prototype;
const native = proto.decodeAudioData;

// A WAV file with one silent sample. The context stays as long as the page: its
// decoder may be stuck.
const probe = new OfflineAudioContext(1, 1, 44100);
const wav = Uint8Array.from(
  atob('UklGRiYAAABXQVZFZm10IBAAAAABAAEARKwAAIhYAQACABAAZGF0YQIAAAAAAA=='),
  (c) => c.charCodeAt(0),
);
// Where the decoder answers, the native method goes back and nothing changes.
const works = new Promise((resolve) => {
  const answered = () => {
    proto.decodeAudioData = native;
    resolve(true);
  };
  native.call(probe, wav.buffer).then(answered, answered);
  setTimeout(resolve, 5000, false);
});

proto.decodeAudioData = function (...args) {
  return works.then((yes) => (yes ? native.apply(this, args) : decodeMp3(this, args[0])));
};

let compiled;

async function decodeMp3(context, data) {
  const input = new Uint8Array(data);
  // minimp3 can read noise out of other formats.
  const id3 = input[0] === 0x49 && input[1] === 0x44 && input[2] === 0x33;
  if (!id3 && !(input[0] === 0xff && (input[1] & 0xe0) === 0xe0)) {
    throw new Error('this browser can only play MP3 files');
  }
  compiled ??= fetch(new URL('mp3-decoder.wasm', import.meta.url))
    .then((response) => response.arrayBuffer())
    .then(WebAssembly.compile);
  // One instance per file: the decoder keeps its state in globals.
  const mp3 = (await WebAssembly.instantiate(await compiled)).exports;
  mp3.decoder_init();
  mp3.decoder_set_mp3_data_size(input.length);
  new Uint8Array(mp3.memory.buffer).set(input, mp3.decoder_mp3_data_offset());
  // ffmpeg's LAME, which writes the stems, adds an "Info" or "Xing" frame. Like
  // the browsers' own decoders, drop it and the encoder's and decoder's delay
  // (1152 + 576 + 529 samples), or the music runs 51 ms behind the lyrics.
  const start = id3 ? 10 + ((input[6] << 21) | (input[7] << 14) | (input[8] << 7) | input[9]) : 0;
  const skip = /Info|Xing/.test(String.fromCharCode(...input.subarray(start, start + 200))) ? 2257 : 0;
  // Seeking to -1 counts the samples of the whole file without decoding it.
  mp3.decoder_seek(-1);
  const channels = mp3.decode_results_num_channels();
  const buffer = context.createBuffer(
    channels,
    mp3.decode_results_num_samples() / channels - skip,
    mp3.decode_results_sampling_rate(),
  );
  const out = Array.from({ length: channels }, (_, c) => buffer.getChannelData(c));
  mp3.decoder_seek(0);
  for (let at = 0; ; ) {
    mp3.decoder_decode(2); // seconds per step
    const length = mp3.decode_results_num_samples() / channels;
    if (!length) return buffer;
    const pcm = new Int16Array(mp3.memory.buffer, mp3.decoder_pcm_data_offset());
    for (let c = 0; c < channels; c++) {
      // Writes before the start of the array are ignored.
      for (let i = 0; i < length; i++) out[c][at + i - skip] = pcm[i * channels + c] / 32768;
    }
    at += length;
    await new Promise((resolve) => setTimeout(resolve)); // let the page draw
  }
}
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

# The optional port: the whole app, phone song queue included, without a login.
# Until one is mapped, other apps can't reach it either.
:8080 {
	bind {$DIRECT_BIND:127.0.0.1}
	# Any web page can send a plain POST to a home address, and upstream runs
	# commands such as clear_all from one. The app's own pages send JSON, which a
	# browser does not let another site send. Uploads check their origin upstream.
	@forged {
		path /api/cmd/*
		not header Content-Type application/json
	}
	# Commands that download and run code on request stay behind Home Assistant's
	# login: add_plugin takes any GitHub address, and trigger_setup installs the
	# tools again.
	@code path /api/cmd/add_plugin /api/cmd/trigger_setup
	route {
		respond @forged 415
		respond @code "Only in Nightingale's Home Assistant sidebar." 403
		import nightingale
	}
}
EOF

# - Songs come from the karaoke folder of Home Assistant's media.
# - Upstream installs PyTorch from PyPI, which on Linux is the CUDA build with
#   gigabytes of NVIDIA libraries. This app uses no GPU, so take the CPU build
#   (upstream installs with `uv pip`, which reads this).
#   TODO: drop UV_TORCH_BACKEND once a release includes
#   https://github.com/rzru/nightingale/pull/231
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
port=$(supervisor /addons/self/info | jq -r '.data.network["8080/tcp"]') || port=
export DIRECT_BIND=127.0.0.1
if [[ $port && $port != null ]]; then
  DIRECT_BIND=0.0.0.0
  if [[ $ip ]]; then
    export NIGHTINGALE_REMOTE_URL="http://$ip:$port"
  fi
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
