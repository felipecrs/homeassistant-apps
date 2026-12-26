# Nightingale

Karaoke from your own music. [Nightingale](https://github.com/rzru/nightingale) takes the vocals out of each song, writes synced lyrics and plays it with a queue that guests add to from their phones.

- Runs a build of [Nightingale](https://nightingale.cafe/docs/docker/)'s development version with fixes that are not in a release yet, on the CPU. amd64 only.
- Opens inside Home Assistant, for administrators, or on an optional port without a login.
- Songs come from the `karaoke` folder of Home Assistant's media.

## First start

1. Start the app, turn on **Show in sidebar** on its page, and open **Nightingale** in the sidebar.
2. Run the setup wizard. It downloads ffmpeg, Python, PyTorch and the other tools into the app's data, about 4 GB.
3. The first analysis also downloads the speech and vocal separation models, about 4.5 GB. On Intel processors it also converts the separation model once, which takes a few more minutes.

## Add songs

1. In Home Assistant, open **Media**, then **My media**, then **karaoke**, and upload audio or video files (`mp3`, `flac`, `m4a`, `ogg`, `mp4`, `mkv` and more). The upload there stops at 20 MB, so copy bigger files (many FLAC songs and videos) to the `media/karaoke` folder over Samba.
2. In Nightingale, press **Rescan library**.
3. Analyze a song, then play it.

Analysis runs on the CPU and is slow: expect many minutes per song on a small PC. The app uses only `media/karaoke` and `media/karaoke-cache`: its security profile blocks the rest of Home Assistant's media.

## Lyrics

The app transcribes the lyrics from the audio. It never downloads them from [LRCLIB](https://lrclib.net/), so the **LRCLIB matches** in the lyrics editor stay empty.

Songs analyzed by an earlier version of this app keep their downloaded lyrics. To replace them, use **Force transcribe** on the song; **Realign** keeps the current words.

## Analyze on a faster computer

Analyses are kept in `media/karaoke-cache`. They are matched to songs by the file's content, so a [second Nightingale](https://nightingale.cafe/docs/library-sources/#sharing-a-cache-between-machines) 1.5.0 on a computer with a graphics card can do the work:

1. Copy the files from its songs cache into `media/karaoke-cache`, and the songs themselves into `media/karaoke`. That Nightingale still downloads lyrics: use **Force transcribe** there to avoid it.
2. Restart the app, so it can also edit and delete the copied files.
3. Press **Rescan library**.

To delete an analysis, use **Delete cache** on the song (or in the library's bulk actions menu) instead of deleting files from the folder: otherwise the app still lists the song as analyzed, and it won't play. **Clear all cache** leaves the analyses alone.

## Phone song queue and access without a login

Guests can browse and queue songs by scanning a QR code. The same port opens the whole app where you can't sign in to Home Assistant, such as in a game console's browser. It is off by default:

1. On the app's **Configuration** tab, under **Network**, set a port for `8080/tcp` (upstream uses 64448).
2. Restart the app. Then open the QR code in Nightingale, or open `http://<your Home Assistant address>:<that port>` for the whole app.

**That port has no login and serves the full app**, even if you set it only for the phone queue. Anyone on your home network can use and edit your library, delete analyses and downloaded models and change the settings. They can also read your saved Navidrome, Jellyfin and Plex passwords and tokens (through `/api/bootstrap`), the settings file, the song database and other files inside the app, and make the app request any web address. It accepts any `Host` name, so a malicious web page you visit could reach it by DNS rebinding.

Don't forward it on your router or publish it through a tunnel or a public reverse proxy. A reverse proxy that only your home network can reach can give it an HTTPS name: another app reaches it at `http://72547810-nightingale:8080`, once the port is set.

Run the setup and install plugins inside Home Assistant: the port refuses both, and its setup screen doesn't say so.

## PlayStation 5 browser

[BrowserPS5](https://github.com/ramalhoboss/BrowserPS5) can't decode audio itself, so a song loaded forever there. Where the browser's decoder never answers, the app now decodes the MP3 with [minimp3](https://github.com/lieff/minimp3) ([CC0](https://github.com/lieff/minimp3/blob/master/LICENSE)), built to WebAssembly by [minimp3-wasm](https://github.com/bashi/minimp3-wasm) ([Apache-2.0](https://github.com/bashi/minimp3-wasm/blob/HEAD/LICENSE)). Other browsers use their own decoder.

BrowserPS5 still plays songs without sound. To find out where the sound is lost, open `http://<your Home Assistant address>:<that port>/audio-test.html` in it, press each button and note the numbers you can hear. The results also go to the app's log. The page is temporary and goes away once the cause is found.

Only MP3 plays there: a song that plays its own file, such as an UltraStar song or one without separated vocals, needs that file to be an MP3.

## Video backgrounds

This build has no [Pixabay](https://pixabay.com/) key, so new video backgrounds can't be downloaded. Videos downloaded before still play.

## Microphones

Browsers only give a page the microphone over HTTPS, so for microphone scoring, open Home Assistant through HTTPS. Scoring has not been tried with a microphone yet.

## Backups

App backups include your settings, profiles and scores. They leave out the downloaded tools and models, so run the setup wizard again after restoring. Songs and analyses are in Home Assistant's media, which is backed up only if you select media in your backup settings. If you restore without them, use **Delete cache** on the affected songs, then analyze them again.
