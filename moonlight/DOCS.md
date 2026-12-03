# Moonlight Web

Stream a PC to your browser from the Home Assistant panel: its desktop, or any
app or game, with sound, keyboard, mouse and gamepads.

- Runs the official [Moonlight Web](https://github.com/MrCreativ3001/moonlight-web-stream)
  image. The PC runs [Sunshine](https://github.com/LizardByte/Sunshine), which
  encodes the screen on its GPU; this app relays the stream to your browser over
  WebRTC without re-encoding it.
- There is no separate login. Each Home Assistant user who opens the panel gets
  a Moonlight Web user with the same name, with their own list of PCs.
- Pairings and settings are in the app's data, which is included in backups.

## Set up a PC

1. Install Sunshine on the PC and open its web UI (`https://localhost:47990`
   on the PC) to set its user name and password.
2. Open the Moonlight Web panel, add the PC by its IP address, and click it.
3. Type the PIN it shows into Sunshine's web UI, on the PIN page.
4. Launch Desktop, or any app Sunshine lists.

## Streaming from outside your home

The panel itself works wherever Home Assistant does. The stream goes straight
from Home Assistant to your browser over UDP, so from outside your network:

- Forward UDP ports 40000 to 40002 on your router to Home Assistant. Each stream
  uses one of them.
- Open Home Assistant over HTTPS. Browsers allow keyboard capture (the Windows
  key, Alt+Tab), gamepads and the lower-latency video decoder only on HTTPS
  pages.

If UDP can't get through (some corporate or mobile networks), pick the WebSocket
transport in the stream settings, or add a TURN server with the
`WEBRTC_ICE_SERVER_0_URL`, `_USERNAME` and `_CREDENTIAL` variables.

## Options

- **Environment variables**: extra variables for Moonlight Web, for example
  `WEBRTC_PORT_RANGE` (`40000:40002` by default, in `MIN:MAX` form), TURN
  servers or `LOG_LEVEL`. See the upstream README for the full list.

## Network

The app runs on the host network, so the WebRTC ports need no translation. Its
web server is reachable only by the Home Assistant panel: Caddy listens on
`172.30.32.1:40080` and takes requests only from the Supervisor, and Moonlight
Web itself listens on `127.0.0.1:40081`.
