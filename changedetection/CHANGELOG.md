## 0.71.5-dev.20261225.4

- **Breaking:** the old Camoufox plugin no longer works, because the patch that kept it going is gone. Switch to [Camoucat](https://github.com/felipecrs/changedetection.io-camoucat#readme): replace the plugin in `EXTRA_PACKAGES`, then choose **Camoucat - stealth Firefox** in Settings, and in any group or monitor that named Camoufox. Anything left on Camoufox is fetched without a browser and shows no error.
- The first check with Camoucat downloads its browser, about 2.5 GB on disk. Let one monitor finish it before the others run.

## 0.71.5-dev.20261225.3

- Backups leave out `/data/cache` and CloakBrowser's browser builds in `/data/cloakbrowser`, which are downloaded again when missing. This applies if `XDG_CACHE_HOME` and `CLOAKBROWSER_CACHE_DIR` point there, as the documentation describes. After a restore, the first checks with those browsers take longer.

## 0.71.5-dev.20261225.2

- No change in behavior. The problem behind the Camoufox patch is now [reported to changedetection](https://github.com/dgtlmoon/changedetection.io/issues/5100).

## 0.71.5-dev.20261225.1

- **Breaking:** a proxy or browser added in Settings may no longer be at a private (local network) address, and `ftp://` addresses can no longer be watched by default.
- Upgraded to upstream 0.71.5 (plus the commits since, up to 2026-12-25). It brings many security fixes, a limit on repeated wrong passwords, "Log out all sessions", monitors pinned to the top of the list, groups that can set the processor, and a 5 minute limit for checks that never finish.
- The image is now based on Debian 13 and Python 3.13. Plugins in `EXTRA_PACKAGES` are installed again for that Python on the first start.
- Camoufox monitors keep using Camoufox. Since 0.71.4, changedetection no longer recognizes the plugin and fetches them with the plain HTTP client without any error, so the app patches that.
- The sign-in fix of 0.71.1-dev.20261206.2 is now part of changedetection itself, so the app no longer patches it.

## 0.71.1-dev.20261206.2

- Fixed "Bad Request: The CSRF session token is missing" when signing in from the public hostname after the app had been opened from the Home Assistant panel. changedetection kept the panel's ingress path as its cookie path for every later request, so the browser never sent the cookie back to the public hostname. It now uses the panel path only on requests that carry it. The build fails if a new upstream version changes that code.

## 0.71.1-dev.20261206.1

- Upgraded to upstream 0.71.1 (plus the commits since, up to 2026-12-06). It brings 10 security fixes, notifications queued to disk with retries and a "Where to send errors?" setting, groups that can set the fetch method, proxy, recheck time and notifications for their watches, and Browser Steps that can be moved up and down to reorder them.
- Everyone is signed out once after this upgrade, because logins are now tied to the current password. Just log in again.
- The viewport patch for browsers that open pages without one, such as Camoufox and CloakBrowser, still applies to this version; the build fails if upstream changes that code.

## 0.70.4-dev.20261120.9

- Fixed fetches failing with `'NoneType' object is not subscriptable` for browsers that open pages without a viewport, such as the CloakBrowser and Camoufox plugins. The page loaded, then the screenshot step crashed. A viewport equal to the window size is now set when there is none. The build fails if a new upstream version changes that code, so the patch is reviewed instead of silently skipped.

## 0.70.4-dev.20261120.8

- Added `git` to the image, so `EXTRA_PACKAGES` can install plugins from `git+https://` addresses.

## 0.70.4-dev.20261120.7

- The image now includes the system libraries a Chromium-based browser needs (and `fonts-liberation`), for plugins that bring their own browser. They are installed from the dependencies of Debian's `chromium` package, without the browser itself, about 30 MB.

## 0.70.4-dev.20261120.6

- The app trusts the `X-Forwarded-*` headers of a reverse proxy again (`USE_X_SETTINGS=1`), as the old app did. Behind a proxy it now knows its public address and https, so absolute links, and the sign-in (OAuth) addresses of its MCP server, are right.
- This alone did not make the Home Assistant panel work: that also needed a URL prefix, which Home Assistant did not send yet. Since Home Assistant 2026.12 it sends it in `X-Forwarded-Prefix`, the header changedetection reads.

## 0.70.4-dev.20261120.5

- Removed the CloakBrowser cache setting added in the previous version: the app stays independent of plugins. If you use that plugin, add `CLOAKBROWSER_CACHE_DIR` with a folder under `/data` (for example `/data/cloakbrowser`) to the environment variables to keep its download across rebuilds.

## 0.70.4-dev.20261120.4

- The CloakBrowser plugin's browser download (about 200 MB) now goes to the app's data folder through `CLOAKBROWSER_CACHE_DIR=/data/cloakbrowser`, so it survives rebuilds. Nothing to set. The libraries Chromium needs are still not included.

## 0.70.4-dev.20261120.3

- Removed Caddy and all URL-prefix handling for ingress, to test whether the Home Assistant panel works without it. The app listens on port 5000 directly.

## 0.70.4-dev.20261120.2

- Ingress and direct access now share port 5000 (`ingress_port` is 5000), so there is no separate ingress port any more.
- Only requests from the Supervisor can set the URL prefix; a client faking `X-Ingress-Path` is ignored.

## 0.70.4-dev.20261120.1

- Replaced nginx with Caddy. Automatic HTTPS and the admin API are off.
- Fixed "Bad Request: The CSRF session token is missing" when using the app through a reverse proxy after opening it from the Home Assistant panel. changedetection kept the ingress cookie path for every later request.

## 0.70.4-dev.20261120

- Now built from upstream's `dev` image (0.70.4 plus newer commits), pinned by digest.

## 0.70.4

- First release: the official changedetection.io image, shown in Home Assistant through ingress, with its data in the app's config folder and optional environment variables.
