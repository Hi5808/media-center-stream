# Stream

One door. You search in **Seerr** or in **TorrServer**. Both use every enabled
Prowlarr indexer. Playback is a temporary stream. Nothing is copied into the
Jellyfin library from this path.

The download-only chapters (Transmission → Sonarr/Radarr → Jellyfin) stay as they
are. This subcategory does not replace them.

```
  Seerr :5055
       │  approve
       ▼
  stream-bridge  →  Prowlarr :9696  (every enabled indexer, 1337x included)
       │                 │
       │                 ▼
       │           best magnet
       ▼
  TorrServer :8090   temp piece cache
       │  play now
       ▼
  browser / VLC / Kodi

  TorrServer search box
       │  every enabled Prowlarr indexer, refreshed by the bridge
       ▼
  same temporary stream
```

Apple's video engine (every browser on iOS, plus Safari on a Mac) decodes HEVC on the device. Other browsers make this machine transcode to H.264. [Players](03-gotchas.md#players) has the hardware split. VLC and Kodi always decode on the device that is playing.

> **Downloading copyrighted material may be illegal where you live.** Same rule as
> the rest of this repo: your own rips, public-domain works, Linux ISOs. You are
> responsible for how you use it.

## Chapters

1. [TorrServer](01-torrserver.md) — magnet in, HTTP stream out, temp cache.
2. [One door](02-one-door.md) — Seerr and the TorrServer search box.
3. [Gotchas](03-gotchas.md)

FlareSolverr for 1337x is already in [chapter 5](https://github.com/Hi5808/media-center-guide/blob/master/docs/05-prowlarr.md). This path
does not configure it again. It searches **every** indexer you enabled there.
