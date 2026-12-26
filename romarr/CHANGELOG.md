## 1.31.1.1

- First release. Same image as upstream's app (1.31.1), with the reading of the options fixed: the Supervisor writes `/data/options.json` readable by root only and ROMarr drops to user 1000 first, so the password set in the options and the library path were ignored. The port 6868 is exposed.
