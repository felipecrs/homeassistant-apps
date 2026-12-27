## 1.5.0-dev.20261227.1

- Saving settings from two places at once can no longer [reset them to their defaults](https://github.com/felipecrs/nightingale/commit/20bc7ce), your library folder included.

## 1.5.0-dev.20261226.5

- The microphone menus [no longer show a long ID code](https://github.com/felipecrs/nightingale/commit/3bdd268) for a saved microphone they can't list, such as over plain HTTP. They say **Saved microphone (not available here)**.

## 1.5.0-dev.20261226.4

- **Turn mic monitoring on again if you had it on.** The switch that plays your mic through the speakers now belongs to each device and starts off, so turning it on in one place no longer makes phones and other devices play their mics too.
- The phone remote's **Monitoring** button still switches it on the device that is playing, during a solo song.
- The temporary sound test page at `/audio-test.html` is gone. The silent songs in BrowserPS5 come from a bug in the browser itself.

## 1.5.0-dev.20261226.3

- Your microphone can [play through the speakers](https://github.com/felipecrs/nightingale/commit/f7df594) on every screen, so you can sing through a sound system. Turn it on with the mic button at the top of the sidebar. If you already had mic monitoring on, you'll now hear yourself in the menus too. The switch is shared by every device that opens the app.
- Scoring now lines your voice up with the part of the song you were singing, so notes sung on time count fully. If you raised **Mic latency compensation** by hand to score better, use **Measure latency** again.
- Each microphone keeps its own latency compensation, and the test now plays five beeps and keeps the middle result. A mic you have not measured uses your old value.
- You can also add reverb, set a volume per microphone, and turn on echo cancellation or noise suppression. Your mic is turned down if it starts to howl.

## 1.5.0-dev.20261226.2

- Lyrics are downloaded from [LRCLIB](https://lrclib.net/) again when it has the song. Songs analyzed while the app blocked it keep their transcribed lyrics until you use **Refetch lyrics & align** on them.
- Lyrics saved with line timings (LRC) [no longer go out of sync](https://github.com/rzru/nightingale/pull/237) after a line with two sentences in it. Use **Realign** on a song to fix it.
- The microphone menu during a song and in the multiplayer setup [shows the microphone in use](https://github.com/felipecrs/nightingale/commit/0df7482) instead of staying empty.

## 1.5.0-dev.20261226.1

- Transcribed lyrics [no longer pick up](https://github.com/rzru/nightingale/pull/234) lines such as "No annotations or descriptions. Go." or rows of dots. To fix a song analyzed before, use **Force transcribe** on it.
- Videos with [embedded cover art](https://github.com/rzru/nightingale/pull/235) show it in the library instead of their first frame. For videos already in the library, use **Refresh metadata**.

## 1.5.0-dev.20261225.7

- A temporary sound test page at `/audio-test.html`, to find where BrowserPS5 loses the sound of a song. Its button results go to the app's log. The page goes away once the cause is found.

## 1.5.0-dev.20261225.6

- Songs that loaded forever in BrowserPS5, a PlayStation 5 web browser, should now play: where the browser's audio decoder never answers, the app decodes the MP3 itself. Not tried on a console yet. Other browsers are unchanged.

## 1.5.0-dev.20261225.5

- **Breaking:** port `8080/tcp` now serves the full app, not only the phone queue, and it has no login. This includes a port you had already set: anyone on your home network can use and edit your library, read saved source passwords and tokens, and read files inside the app. Remove the port if you don't want that.
- The port opens the full app without Home Assistant, such as in a game console's browser. Setup and plugin installation still need Home Assistant's sidebar.
- Saving settings no longer changes the data folder, cache folders or library sources, and names sent by a client can no longer point outside Nightingale's folders.

## 1.5.0-dev.20261225.2

- The phone queue port serves only the phone queue.

## 1.5.0-dev.20261225.1

- **Breaking:** amd64 only for now, because the build used here has no aarch64 image.
- Nightingale's development version with four fixes that are not in a release yet: [titles from video tags](https://github.com/rzru/nightingale/pull/227), [no timeout on long songs](https://github.com/rzru/nightingale/pull/228), [recovery from CUDA out of memory](https://github.com/rzru/nightingale/pull/229) and [OpenVINO](https://github.com/rzru/nightingale/pull/230).
- Vocal separation is faster on Intel processors. Run the setup again when the app asks, which downloads the tools again (about 4 GB).
- Long songs no longer fail after an hour.
- For titles of videos already in the library, use **Refresh metadata**.
- New video backgrounds can't be downloaded: this build has no Pixabay key.

## 1.5.0.2

- Port 64448 is now off by default. Set a port under the app's **Configuration** tab to use the phone song queue.
- Analyzed songs now live in `media/karaoke-cache`, so app backups no longer include them.
- Nightingale now opens inside Home Assistant. Turn on **Show in sidebar** on the app's page for a sidebar entry.
- Analyses made on a faster computer can be copied into `media/karaoke-cache`.

## 1.5.0.1

- First release: Nightingale 1.5.0.
