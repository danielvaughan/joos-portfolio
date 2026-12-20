# What's been changed in this copy

This is JSSpeccy 3.2 by Matt Westcott, licensed under GPL-3.0: see [COPYING](COPYING). The whole of the original is in
[source-v3.2.tar.gz](source-v3.2.tar.gz). It's the same copy that plays the demos on the Dalex Software website. Two things are different.

1. In `jsspeccy.js`, `this.msPerFrame=20,` is now `this.msPerFrame=20,window.__zxEmu=this,` so the page can start it, stop it and press its keys.
2. In `jsspeccy-worker.js`, there's one extra message, `peek`, which reads the memory back. It's only for testing.
