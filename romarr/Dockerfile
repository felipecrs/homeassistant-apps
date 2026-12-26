# Upstream's image, pinned by digest so builds are reproducible. To update: pick
# the new digest (`regctl image digest ghcr.io/blizzhacker/romarr:latest`) and
# bump `version` in config.yaml.
FROM ghcr.io/blizzhacker/romarr:latest@sha256:3da36fece71094dca735dda49da04fc366238d29f86ac91ec9163cf585a5b801

# Upstream's Home Assistant app is the same image and reads /data/options.json
# itself. Two bugs make its options page do nothing on Home Assistant:
#
# 1. The Supervisor writes /data/options.json owned by root with mode 0600.
#    The entrypoint drops to PUID:PGID (1000) before Python reads it, so the
#    read fails with EACCES and every option is ignored: the password stays
#    unclaimed and the library kind falls back. Make it readable while still root.
# 2. The entrypoint exports LIBRARY_PATH=/roms when it is unset, before Python
#    runs. Python then sees LIBRARY_PATH in the environment and treats the
#    library_path option as "already decided by the environment", so the option
#    is never applied. With an options file there is always one (the option has
#    a default), so the /roms fallback only stays for plain Docker runs without
#    Home Assistant options.
#
# Each assert fails the build if upstream changes the line, so the patches are
# never silently skipped.
# TODO: remove once upstream's entrypoint reads the options as root and stops
# forcing LIBRARY_PATH=/roms under Home Assistant (github.com/BlizzHacker/romarr/issues).
RUN python - <<'PY'
import pathlib
path = pathlib.Path("/entrypoint.sh")
source = path.read_text()
for old, new in (
    ('echo "ROMarr: starting as ${PUID}:${PGID} with umask ${UMASK}"\nexec su-exec "${PUID}:${PGID}" "$@"\n',
     'chmod a+r /data/options.json 2>/dev/null || true\n' + 'echo "ROMarr: starting as ${PUID}:${PGID} with umask ${UMASK}"\nexec su-exec "${PUID}:${PGID}" "$@"\n'),
    ('if [ -z "${LIBRARY_PATH}" ] && [ -z "${ROMM_LIBRARY}" ]; then\n',
     'if [ -z "${LIBRARY_PATH}" ] && [ -z "${ROMM_LIBRARY}" ] && [ ! -e /data/options.json ]; then\n'),
):
    assert source.count(old) == 1, "upstream changed /entrypoint.sh: review the options patches"
    source = source.replace(old, new)
path.write_text(source)
PY

ENTRYPOINT ["/entrypoint.sh"]
CMD ["python", "-m", "romarr"]
