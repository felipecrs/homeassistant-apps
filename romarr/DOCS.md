# ROMarr

The *arr for games: request a title, ROMarr searches your indexers and files the ROM into your library.

Upstream's [Home Assistant app](https://github.com/BlizzHacker/romarr) is the same and recommends
adding the upstream repository. Use this app instead when the options page is ignored: the
Supervisor writes `/data/options.json` as root with mode 0600, and upstream drops to user 1000
before reading it, so the password stays unclaimed and the library falls back to `/roms`. This
build makes the file readable first.

[Runs as the mapped user](https://github.com/BlizzHacker/romarr/blob/main/docs/INSTALL.md) (`PUID`,
`PGID`, `UMASK`, default 1000:1000) and files into the `media` and `share` shares, so a library
server such as RomM sees the same folder.

Set `romarr_password` and the Prowlarr connection before starting. TorBox, indexers and the library
are configured in the web interface under Settings; the options only seed the connection.

The web interface is on port 6868, not in the sidebar: ROMarr does not understand the prefix Home
Assistant adds to ingress paths.
