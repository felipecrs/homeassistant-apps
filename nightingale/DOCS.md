# Nightingale

Karaoke from your own music. [Nightingale](https://github.com/rzru/nightingale) takes the vocals out of each song, writes synced lyrics and plays it with a queue that guests add to from their phones.

- Runs the server image of the pinned [Nightingale](https://nightingale.cafe/docs/docker/) release, on the CPU.
- Songs come from the `karaoke` folder of Home Assistant's media.

**The web UI has no login.** Anyone who can reach port 64448 can use it, so keep it on your home network: don't publish it through a tunnel or a public reverse proxy.

## First start

1. Start the app and open `http://<your Home Assistant IP>:64448`. **Open web UI** on the app page works when you use Home Assistant through its local address, not through a tunnel or remote URL.
2. Run the setup wizard. It downloads ffmpeg, Python, PyTorch and the other tools into the app's data, about 4.5 GB.
3. The first analysis also downloads the speech and vocal separation models, about 4 GB.

There is no sidebar panel: the web UI calls its server from the root of the host, so it can't run under Home Assistant's ingress path.

## Add songs

1. In Home Assistant, open **Media**, then **My media**, then **karaoke**, and upload audio or video files (`mp3`, `flac`, `m4a`, `ogg`, `mp4`, `mkv` and more). The upload there stops at 20 MB, so copy bigger files (many FLAC songs and videos) to the `media/karaoke` folder over Samba.
2. In Nightingale, press **Rescan library**.
3. Analyze a song, then play it.

Analysis runs on the CPU and is slow: with the default settings expect well over half an hour per song on a small PC. The app uses only `media/karaoke`: its security profile blocks the rest of Home Assistant's media.

## Phones and microphones

Scan the queue QR code with a phone on your network to browse and queue songs.

Microphone scoring needs HTTPS, because browsers only give a page the microphone over a secure connection. This app serves plain HTTP, so it has no scoring.

## Backups

Backups include your settings, profiles, scores and analyzed songs. They leave out the downloaded tools and models (and your media folder has its own backup option). After restoring, run the setup wizard again.
