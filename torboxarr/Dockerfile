# Upstream's image, pinned by digest so builds are reproducible. To update: pick
# the new digest (`regctl image digest mrjoiny/torboxarr:1.0.5`) and bump
# `version` in config.yaml. Upstream ships amd64 and arm64 only.
FROM mrjoiny/torboxarr:1.0.5@sha256:74451e3085d3c1fb65d2ea0af1ce15eda47133d50a406fc038b84e937b5c4915

# TorBoxarr reads its settings from the environment only, and Home Assistant
# passes app options as /data/options.json, never as environment variables.
# This shim translates the options file into TORBOXARR_* variables, then hands
# over to upstream's /entrypoint.sh, which drops root PUID:PGID.
# TODO: remove once upstream reads /data/options.json itself.
COPY --chmod=0755 <<'ENTRY' /ha-entrypoint.sh
#!/bin/sh
set -eu

opts=/data/options.json
if [ -f "$opts" ]; then
    chmod a+r "$opts" 2>/dev/null || true
    eval "$(python3 - "$opts" <<'PY'
import json, shlex, sys
opts = json.load(open(sys.argv[1]))
env = {
    "torbox_api_token": "TORBOXARR_TORBOX_API_TOKEN",
    "qbit_password": "TORBOXARR_QBIT_PASSWORD",
    "sab_api_key": "TORBOXARR_SAB_API_KEY",
    "data_root": "TORBOXARR_DATA_ROOT",
    "log_level": "TORBOXARR_LOG_LEVEL",
}
for key, var in env.items():
    value = str(opts.get(key, "") or "")
    if value:
        print(f"export {var}={shlex.quote(value)}")
PY
)"
fi

export PUID="${PUID:-1000}"
export PGID="${PGID:-1000}"
exec /entrypoint.sh
ENTRY

# python3 is only needed by the options shim above, not by TorBoxarr itself.
RUN apk add --no-cache python3

ENTRYPOINT ["/ha-entrypoint.sh"]
