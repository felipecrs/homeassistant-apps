# Upstream's server image. Its first launch downloads ffmpeg, uv, Python,
# PyTorch, WhisperX and Demucs into /data.
FROM docker.io/razzaru/nightingale:1.5.0@sha256:f0204e78b83d578cec8287fbcdfe069d682c17cf398dfbe0528ad4890c72f699

# curl and jq ask the Supervisor for the address the phone QR code should show.
USER root
RUN apt-get update \
    && apt-get install -y --no-install-recommends curl jq \
    && rm -rf /var/lib/apt/lists/*

# - Songs come from the karaoke folder of Home Assistant's media.
# - Upstream installs PyTorch from PyPI, which on Linux is the CUDA build with
#   gigabytes of NVIDIA libraries. This app uses no GPU, so take the CPU build
#   (upstream installs with `uv pip`, which reads this).
ENV NIGHTINGALE_LIBRARY_PATH=/media/karaoke \
    UV_TORCH_BACKEND=cpu

COPY --chmod=755 <<'EOF' /run.sh
#!/usr/bin/env bash
set -euo pipefail

mkdir -p "$NIGHTINGALE_LIBRARY_PATH"

# Upstream runs as its own user, but the app's data folder belongs to root.
find /data ! -user nightingale -exec chown -h nightingale: {} +

# The phone queue QR code needs the address of the Home Assistant host. From
# inside the app, Nightingale only knows the container's. The Supervisor socket
# is root's, so the web server, which has no login, can't use it.
supervisor() { curl -fsS -m 10 --unix-socket "$SUPERVISOR_SOCKET" "http://supervisor$1"; }
ip=$(supervisor /network/info | jq -er 'first(.data.interfaces[] | select(.primary)).ipv4.address[0] | split("/")[0]') || ip=
port=$(supervisor /addons/self/info | jq -er '.data.network["8080/tcp"]') || port=
if [[ $ip && $port ]]; then
  export NIGHTINGALE_REMOTE_URL="http://$ip:$port"
fi

# No nice: apps already get equal CPU shares, so song analysis can't starve
# Home Assistant or other apps, and nice only ranks processes within one app.
exec setpriv --reuid=nightingale --regid=nightingale --init-groups nightingale
EOF

ENTRYPOINT ["/run.sh"]
