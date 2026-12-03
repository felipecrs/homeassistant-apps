## 3.0.2.3

- Fixed pairing: the PIN never showed, and pairing failed after 5 minutes with `PairError`. Home Assistant compressed the streamed response that carries the PIN, which held it back until the stream ended. The list of PCs also loads as it arrives now.

## 3.0.2.2

- Fixed the app not starting (`curl: (22) The requested URL returned error: 404`): it now reads the panel's address from the Supervisor's `/addons/self/info`, which current Supervisor versions answer.

## 3.0.2.1

- First version: Moonlight Web 3.0.2 in the Home Assistant panel, signed in as your Home Assistant user, streaming over WebRTC on UDP ports 40000 to 40002.
