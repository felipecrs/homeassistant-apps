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

## Analyze on a faster computer

Analyses are kept in `media/karaoke-cache`. They are matched to songs by the file's content, so a [second Nightingale](https://nightingale.cafe/docs/library-sources/#sharing-a-cache-between-machines) 1.5.0 on a computer with a graphics card can do the work:

1. Copy the files from its songs cache into `media/karaoke-cache`, and the songs themselves into `media/karaoke`.
2. Restart the app, so it can also edit and delete the copied files.
3. Press **Rescan library**.

To delete an analysis, use **Delete cache** on the song (or in the library's bulk actions menu) instead of deleting files from the folder: otherwise the app still lists the song as analyzed, and it won't play. **Clear all cache** leaves the analyses alone.

## Phone song queue

Guests can browse and queue songs by scanning a QR code. It needs a port, which is off by default:

1. On the app's **Configuration** tab, under **Network**, set a port for `8080/tcp` (upstream uses 64448).
2. Restart the app, then open the QR code in Nightingale.

**That port has no login.** It serves only the phone queue: anyone who can reach it can browse your songs, queue them and control playback. Keep it on your home network: don't publish it through a tunnel or a public reverse proxy.

## Full app without a login

To use all of Nightingale where you can't or don't want to sign in to Home Assistant, such as in a game console's browser:

1. On the app's **Configuration** tab, under **Network**, set a port for `8082/tcp`.
2. Restart the app, then open `http://<your Home Assistant address>:<that port>`.

**That port has no login and gives full control:** anyone who can reach it can play and edit your library, delete analyses and downloaded models, and change the settings. Use it on your home network only: don't forward it on your router or publish it through a tunnel or a public reverse proxy.

A reverse proxy that only your home network can reach can give it an HTTPS name. Another app reaches it at `http://72547810-nightingale:8082`, once the port is set.

## Video backgrounds

This build has no [Pixabay](https://pixabay.com/) key, so new video backgrounds can't be downloaded. Videos downloaded before still play.

## Microphones

Browsers only give a page the microphone over HTTPS, so for microphone scoring, open Home Assistant through HTTPS. Scoring has not been tried with a microphone yet.

## Backups

App backups include your settings, profiles and scores. They leave out the downloaded tools and models, so run the setup wizard again after restoring. Songs and analyses are in Home Assistant's media, which is backed up only if you select media in your backup settings. If you restore without them, use **Delete cache** on the affected songs, then analyze them again.
