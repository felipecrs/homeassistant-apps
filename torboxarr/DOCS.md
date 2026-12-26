# TorBoxarr

Pretends to be qBittorrent or SABnzbd so *arr apps (Lidarr, Sonarr, Radarr) can use TorBox as their download backend. It accepts a torrent through the qBittorrent Web API, submits it to TorBox, waits for TorBox to finish, downloads the files into `data_root`, and puts them where the *arr app expects to find them.

There is no web interface. Point *arr apps at it as a qBittorrent download client: host `72547810-torboxarr` (or the Tailscale/LAN address and port 8085), port `8085`, username `admin`, password `qbit_password`, category the same one the *arr uses (for example `lidarr`).

Set `torbox_api_token`, `qbit_password` and `sab_api_key` before starting. `data_root` defaults to `/media/torboxarr`: the folder must be under `/media` (or a subfolder) so the *arr app and the library server see the same files.

It runs as user 1000:1000 (`PUID`, `PGID`) and writes to the `media` share, so the *arr app and the library server see the same files.
