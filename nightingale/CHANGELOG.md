## 1.5.0-dev.20261225.1

- **Breaking:** amd64 only for now, because the build used here has no aarch64 image.
- Nightingale's development version with four fixes that are not in a release yet: [titles from video tags](https://github.com/rzru/nightingale/pull/227), [no timeout on long songs](https://github.com/rzru/nightingale/pull/228), [recovery from CUDA out of memory](https://github.com/rzru/nightingale/pull/229) and [OpenVINO](https://github.com/rzru/nightingale/pull/230).
- Vocal separation is faster on Intel processors. Run the setup again when the app asks, which downloads the tools again (about 4 GB).
- Long songs no longer fail after an hour.
- For titles of videos already in the library, use **Refresh metadata**.
- New video backgrounds can't be downloaded: this build has no Pixabay key.
- Nightingale now has plugins, which can run code. See the warning about the phone queue port in the documentation.

## 1.5.0.2

- Port 64448 is now off by default. Set a port under the app's **Configuration** tab to use the phone song queue.
- Analyzed songs now live in `media/karaoke-cache`, so app backups no longer include them.
- Nightingale now opens inside Home Assistant. Turn on **Show in sidebar** on the app's page for a sidebar entry.
- Analyses made on a faster computer can be copied into `media/karaoke-cache`.

## 1.5.0.1

- First release: Nightingale 1.5.0.
