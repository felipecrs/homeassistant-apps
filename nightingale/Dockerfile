# Upstream's development version with fixes that are not in a release yet,
# built from https://github.com/felipecrs/nightingale/tree/home. Its setup
# downloads ffmpeg, uv, Python, PyTorch, WhisperX and Demucs into /data.
# TODO: go back to razzaru/nightingale once a release includes all of
# https://github.com/rzru/nightingale/pull/227 (titles from video tags),
# https://github.com/rzru/nightingale/pull/228 (no timeout on long songs),
# https://github.com/rzru/nightingale/pull/229 (CUDA out of memory),
# https://github.com/rzru/nightingale/pull/230 (OpenVINO) and the save_config
# change, which has no upstream pull request yet
# (https://github.com/felipecrs/nightingale/commit/184f18c), and put aarch64
# back in config.yaml.
FROM ghcr.io/felipecrs/nightingale:sha-624a2f9@sha256:e714c47077a15d4c769481ec2c04cc016fa9872da634c37c50f037efc3da2a4c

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
# Port 8080 refuses two commands by name, so fail when upstream renames them.
# It rejects these arguments before anything runs. Never send trigger_setup an
# empty body: that starts the setup.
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
replace index.html 1 '<script type="module" ' '<script type="module" src="./assets/ps5-audio.js"></script><script type="module" '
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

# In BrowserPS5, a web browser for the PlayStation 5, Web Audio is heard for a
# fraction of a second and then not at all, while <audio> elements play. There,
# and only there, the song player gets a stand-in AudioContext made of them. It
# is told apart by its lack of WebRTC, which can be checked before the player
# makes its context.
# TODO: remove the script and its line in index.html once BrowserPS5
# (https://github.com/ramalhoboss/BrowserPS5) plays Web Audio.
COPY <<'EOF' /opt/web/assets/ps5-audio.js
if (!window.RTCPeerConnection) {
  // To the app's log (audio-test-log in the Caddyfile).
  const log = (line) =>
    fetch(new URL(`../audio-test-log?line=${encodeURIComponent(line)}`, import.meta.url));

  // The player hands decodeAudioData the bytes it fetched. Remember where they
  // came from, so that the element can play that address.
  const urls = new WeakMap();
  const read = Response.prototype.arrayBuffer;
  Response.prototype.arrayBuffer = async function () {
    const data = await read.call(this);
    urls.set(data, this.url);
    return data;
  };

  const node = (target) => Object.assign(target, {
    out: null,
    connect(to) {
      return (this.out = to);
    },
  });

  // Only what use-audio-player.ts uses.
  window.AudioContext = class {
    destination = {};
    state = 'running';
    #elements = [];
    #playing = new Set(); // the music first, as the player starts it
    #time = 0;
    #at = 0; // where the music was when #time last moved
    #logged = false;

    // The player places the lyrics with this: it follows the music's element,
    // counted in seconds at normal speed.
    get currentTime() {
      const [music] = this.#playing;
      const element = music?.buffer.element;
      if (element && !element.seeking && element.currentTime > this.#at) {
        this.#time += (element.currentTime - this.#at) / element.playbackRate;
        this.#at = element.currentTime;
      }
      return this.#time;
    }

    // In place of the decoded song, an element that plays the stem. It has no
    // channels to read, so pitch scoring gets an empty track.
    async decodeAudioData(data) {
      const element = new Audio(urls.get(data));
      element.preload = 'auto';
      // Web Audio's playbackRate moves the pitch with the speed.
      element.preservesPitch = false;
      this.#elements.push(element);
      await new Promise((resolve, reject) => {
        const fail = (why) => {
          clearTimeout(timer);
          log(why);
          reject(new Error(why));
        };
        const timer = setTimeout(() => {
          if (element.hasAttribute('src')) fail('the audio element did not load in 30 s');
        }, 30000);
        element.addEventListener('error', () => fail(`audio element error ${element.error?.code}`));
        element.addEventListener('durationchange', () => {
          if (!Number.isFinite(element.duration) || !element.duration) return;
          clearTimeout(timer);
          resolve();
        });
      });
      return { element, duration: element.duration, numberOfChannels: 0, sampleRate: 44100 };
    }

    createGain() {
      const update = () => this.#setVolumes();
      let value = 1;
      return node({
        gain: {
          get value() {
            return value;
          },
          set value(v) {
            value = v;
            update();
          },
        },
      });
    }

    // An element's volume is the product of the gains on its way out.
    #setVolumes() {
      for (const source of this.#playing) {
        let volume = 1;
        let to = source.out;
        for (; to && to !== this.destination; to = to.out) volume *= to.gain.value;
        source.buffer.element.volume = to ? volume : 0;
      }
    }

    createBufferSource() {
      const playing = this.#playing;
      const source = node(new EventTarget());
      let rate = 1;
      source.playbackRate = {
        get value() {
          return rate;
        },
        set value(v) {
          rate = v;
          if (playing.has(source)) source.buffer.element.playbackRate = v;
        },
      };
      source.start = (_, offset = 0) => {
        const { element, duration } = source.buffer;
        // At the end, play() would start the song again.
        if (offset >= duration) {
          setTimeout(() => source.dispatchEvent(new Event('ended')));
          return;
        }
        if (!playing.size) {
          this.#at = offset;
          this.#logSong(element);
        }
        playing.add(source);
        element.onended = () => {
          playing.delete(source);
          source.dispatchEvent(new Event('ended'));
        };
        // Every seek goes back to the server in BrowserPS5: skip the needless ones.
        // shortcut: two elements are not locked together like two Web Audio
        // sources; resync them if the log shows the vocals far from the music.
        if (Math.abs(element.currentTime - offset) > 0.05) element.currentTime = offset;
        element.playbackRate = rate;
        this.#setVolumes();
        element.play().catch((error) => log(`play() failed: ${error.name}: ${error.message}`));
      };
      source.stop = () => {
        if (playing.delete(source)) source.buffer.element.pause();
      };
      return source;
    }

    // Once per song: that it plays, and how far apart its two elements are.
    #logSong(music) {
      if (this.#logged) return;
      this.#logged = true;
      music.addEventListener('playing', () => {
        const seekable = music.seekable.length ? music.seekable.end(0) : 0;
        log(`playing a song of ${music.duration.toFixed(1)} s, seekable to ${seekable.toFixed(1)} s`);
        setTimeout(() => {
          const [first, second] = [...this.#playing].map((source) => source.buffer.element);
          if (!second) return;
          const gap = Math.round((second.currentTime - first.currentTime) * 1000);
          log(`10 s later the guide vocals are ${gap} ms from the music`);
        }, 10000);
      }, { once: true });
    }

    resume() {
      return Promise.resolve();
    }

    close() {
      this.state = 'closed';
      this.#playing.clear();
      for (const element of this.#elements.splice(0)) {
        element.pause();
        element.removeAttribute('src');
        element.load();
      }
      return Promise.resolve();
    }
  };

  log('no WebRTC: songs play through audio elements');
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
	handle /audio-test-log {
		log_append line {query.line}
		respond 204
	}
	handle {
		root * /opt/web
		# The files keep upstream's names while their content is ours.
		header Cache-Control no-cache
		try_files {path} /index.html
		file_server
	}
}

# The lines ps5-audio.js sends to the app's log. Nothing else is logged, and
# nothing of the request.
# TODO: remove the audio-test-log parts once the log shows songs playing in
# BrowserPS5.
(audio-test-log) {
	log {
		output stderr
		format filter {
			wrap json
			fields {
				request delete
				resp_headers delete
				user_id delete
			}
		}
	}
	@unlogged not path /audio-test-log
	log_skip @unlogged
}

# Home Assistant's sidebar. Only the Supervisor may connect: the app has no
# login of its own.
:8099 {
	import audio-test-log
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
	import audio-test-log
	# Any web page can send a plain POST to a home address, and upstream runs
	# commands such as clear_all from one. The app's own pages send JSON, which a
	# browser does not let another site send. Uploads check their origin upstream.
	@forged {
		path /api/cmd/*
		not header Content-Type application/json
	}
	# Commands that download and run code on request stay behind Home Assistant's
	# login: add_plugin takes any GitHub address, and trigger_setup installs the
	# tools into folders the request names, emptying one first.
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
