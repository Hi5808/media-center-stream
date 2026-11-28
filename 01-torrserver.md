# 1. TorrServer

[TorrServer](https://github.com/YouROK/TorrServer) is the server-side version of
opening a magnet in VLC. You give it a magnet. It fetches pieces in order and
serves an HTTP stream a browser, VLC, or Kodi can open before the torrent is
finished.

What it stores is a **piece cache**, not the original `.mkv`. With **Use disk**
off, that cache is a small RAM window (default 64 MB) and the rest of the file
is never on disk. With **Use disk** on, pieces land under the save path as
TorrServer's own cache files. This path does not copy either form into Jellyfin.

This was written against TorrServer **MatriX.152**. The image below is the
upstream tag `latest`, which is the tag the project publishes.

## Docker Compose

This repo's [`compose.yaml`](compose.yaml) runs TorrServer on its own.
Seerr, Prowlarr, and FlareSolverr stay in
[media-center-guide](https://github.com/Hi5808/media-center-guide).

```bash
docker compose up -d
```

| | |
|---|---|
| Image | `ghcr.io/yourok/torrserver:latest` |
| UI | `http://<TAILSCALE_IP>:8090` |
| Cache on the host | `${DATA_ROOT}/torrserver` → `/opt/ts` in the container |
| Published address | `${BIND_IP}` only, same as the other services |

Create the directory before the first start, owned by the same `PUID`/`PGID` as
the rest of the stack:

```bash
sudo install -d -o "$(id -u)" -g "$(id -g)" /srv/data/torrserver
```

## Bare metal

```bash
docker run -d --name torrserver --restart unless-stopped \
  -p <TAILSCALE_IP>:8090:8090 \
  -v /srv/data/torrserver:/opt/ts \
  ghcr.io/yourok/torrserver:latest
```

Do not publish `0.0.0.0:8090`. The UI adds magnets and reads the stream.

## Cache settings

In the TorrServer UI: **Settings → Cache**.

| Setting | Value |
|---|---|
| Use disk | off, unless you want the piece cache to survive a restart |
| Remove cache on drop | on, if Use disk is on |

The RAM cache is dropped when you remove the torrent, or 30 seconds after the
last player disconnects (`TorrentDisconnectTimeout`). **Remove cache on drop**
only applies to a disk cache.

Playback starts from the first pieces. A 64 MB window never holds the whole file.

While a title is playing, this box is in the swarm and it uploads. The
Transmission `ratio-limit=0` setting from chapter 2 does not apply here.
Setting the upload limit to 0 makes peers stall the stream.
