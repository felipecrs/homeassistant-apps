# Upstream's dev build (0.71.5 + newer commits), pinned by digest so builds are
# reproducible. To update: pick the new digest and bump `version` in config.yaml.
FROM ghcr.io/dgtlmoon/changedetection.io:dev@sha256:0c3a7f65f9d4945a1845e0707eee0a63cfc6312668e5aa311458ee0c5b38006d

# The system libraries a Chromium-based browser needs, for plugins that bring
# their own browser. They are the dependencies of Debian's chromium package
# (without recommends), so there is no list to maintain, and the browser itself
# is not installed: only chromium-common and virtual packages are filtered out.
# Chromium's dependencies include no font, so fonts-liberation is added.
# git lets EXTRA_PACKAGES install plugins from git+https:// addresses.
RUN apt-get update \
    && apt-get install -y --no-install-recommends fonts-liberation git \
        $(apt-cache depends --no-recommends --no-suggests --no-conflicts --no-breaks --no-replaces --no-enhances chromium \
            | awk '/^ *\|?Depends:/ {print $2}' | grep -vE '^(chromium|<)') \
    && rm -rf /var/lib/apt/lists/*

# Screenshots assume every page has a viewport, but stealth browsers (CloakBrowser,
# Camoufox) open pages without one, so the fetch dies with "'NoneType' object is
# not subscriptable" right after the page loaded. Pin a viewport equal to the
# window size when there is none. The assert fails the build if a new upstream
# digest changes that line, so the patch is never silently skipped; drop it once
# upstream handles it (see the pull request "Make browser viewport configurable").
RUN python - <<'PY'
import pathlib
path = pathlib.Path("/app/changedetectionio/content_fetchers/playwright.py")
source = path.read_text()
old = "    original_viewport = page.viewport_size\n"
new = old + (
    "    if original_viewport is None:\n"
    "        window = await page.evaluate('({width: window.innerWidth, height: window.innerHeight})')\n"
    "        original_viewport = {'width': window['width'] or 1280, 'height': window['height'] or 1024}\n"
    "        await page.set_viewport_size(original_viewport)\n"
)
assert source.count(old) == 1, "upstream changed capture_full_page_async: review the viewport patch"
path.write_text(source.replace(old, new))
PY

# Since 0.71.4, changedetection only resolves a plugin fetcher whose name starts
# with "html_". The Camoufox plugin registers "extra_browser_camoufox", so its
# watches fell back to the plain HTTP client without any error. Accept every
# registered plugin fetcher again, as 0.71.3 did.
# TODO: remove once changedetection accepts plugin names without "html_" again
# (https://github.com/dgtlmoon/changedetection.io/issues/5100), or once the
# Camoufox plugin (github.com/alexferrari88/changedetection.io-camoufox) renames
# its fetcher to html_camoufox and the watches are switched to that name.
# Upstream only showing an error on the watch is not enough to drop this.
RUN python - <<'PY'
import pathlib
path = pathlib.Path("/app/changedetectionio/content_fetchers/__init__.py")
source = path.read_text()
for old, new in (
    ("    if not backend_name or not backend_name.startswith('html_'):\n",
     "    if not backend_name or not (backend_name.startswith('html_') or backend_name in _plugin_fetchers):\n"),
    ("    if backend_name.startswith('extra_browser_'):\n",
     "    if backend_name.startswith('extra_browser_') and backend_name not in _plugin_fetchers:\n"),
):
    assert source.count(old) == 1, "upstream changed the fetcher lookup: review the plugin fetcher patch"
    source = source.replace(old, new)
path.write_text(source)
PY

# Export the "env_vars" option as environment variables, then hand over to
# upstream's entrypoint. The datastore is the app's /config folder.
COPY --chmod=755 <<'EOF' /run.sh
#!/usr/bin/env bash
set -euo pipefail
eval "$(python3 - <<'PY'
import json, shlex
for e in json.load(open("/data/options.json")).get("env_vars", []):
    print(f"export {e['name']}={shlex.quote(e.get('value') or '')}")
PY
)"
exec /docker-entrypoint.sh python ./changedetection.py -d /config
EOF

ENTRYPOINT ["/run.sh"]
