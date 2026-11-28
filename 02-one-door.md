# 2. One door

Seerr is where you find the title. Seerr has no TorrServer target and no button
that runs after you finish watching, so [`scripts/stream-bridge.py`](scripts/stream-bridge.py)
is the handoff.

```
Seerr approve
    → bridge
        → Prowlarr search (every enabled indexer)
        → best magnet
        → TorrServer

TorrServer search box
    → the same Prowlarr indexers, as Torznab feeds
    → you press play in TorrServer
```

1337x is one indexer in that search, not the only one. It still needs the
FlareSolverr tag from [chapter 5](https://github.com/Hi5808/media-center-guide/blob/master/docs/05-prowlarr.md)
(`http://flaresolverr:8191` on Compose, `http://127.0.0.1:8191` on bare metal).
Indexers without that tag are queried the same way.

## Run the bridge

The bridge is a host script. It uses the Python standard library only. It binds
localhost unless you set `BRIDGE_BIND`.

```bash
export PROWLARR_URL=http://127.0.0.1:9696
export PROWLARR_API_KEY=<PROWLARR_API_KEY>
export TORRSERVER_URL=http://127.0.0.1:8090
export BRIDGE_BIND=127.0.0.1
export BRIDGE_PORT=8765
python3 scripts/stream-bridge.py
```

On Compose, Prowlarr and TorrServer publish on `${BIND_IP}`. The Torznab host
written into TorrServer is `PROWLARR_URL`, so inside Compose set that to
`http://prowlarr:9696`.

Leave it running under systemd or `tmux`. State is
`${STATE_PATH:-/var/lib/stream-bridge/state.json}` and holds the hash, title,
and type for each request so the bridge page can link the stream.

## Seerr webhook

**Settings → Notifications → Webhook.**

| Field | Value |
|---|---|
| URL | `http://127.0.0.1:8765/hook` |
| Auth header | empty, unless you set `BRIDGE_TOKEN` (then `Authorization: Bearer <token>`) |

Enable the notification on **Media Approved** and **Media Auto Approved**.
The bridge ignores other events.

From inside the Seerr container, `127.0.0.1` is the container, not the host.
On Compose use `http://<TAILSCALE_IP>:8765/hook` and set `BRIDGE_BIND` to that
same Tailscale address. Do not bind the bridge on the LAN.

Seerr still has its Radarr and Sonarr apps from the main guide. Turn **automatic
search off** on those download clients' Sonarr/Radarr side if a Seerr request
should not also grab a full Transmission download. This door does not send the
magnet to Transmission.

## What the bridge does on approve

1. Reads the title and `movie` or `tv` from the webhook.
2. `GET /api/v1/search` on Prowlarr with **no indexer id**, categories `2000`
   for a movie and `5000` for a series. Every enabled indexer runs.
3. Picks the result with the most seeders that has a magnet or a download URL.
4. `POST /torrents` `{"action":"add",...}` on TorrServer.
5. Remembers the hash. The play URL is logged and shown on the bridge page.

Open a title from the bridge page, or paste the play URL into VLC. Direct-play
the release. Do not transcode this live stream on an RK3588.

## TorrServer search

Every 60 seconds the bridge reads `GET /api/v1/indexer` and writes one Torznab
entry per enabled torrent indexer:

| Field | Value |
|---|---|
| Host | `{PROWLARR_URL}/{indexer id}` |
| Key | the Prowlarr API key |
| CatType | `all` |

`EnableTorznabSearch` is turned on. TorrServer's search box queries every entry
in that list. A disabled indexer is left out on the next sync. Usenet indexers
are left out. An empty Prowlarr indexer list means the search box has nothing
to query until you add one.

`PROWLARR_URL` must be a host TorrServer can reach. On Compose that is
`http://prowlarr:9696`, not `127.0.0.1`.

## Jellyfin version

`docker-compose/compose.yaml` pins `linuxserver/jellyfin:10.9.11`. The Seerr
notes in [gotchas](https://github.com/Hi5808/media-center-guide/blob/master/docs/08-gotchas.md) were checked against **Jellyfin 12.4**
with Seerr `v3.5.2`. Those are not the same pin. This chapter does not retag
Jellyfin. If Seerr sign-in fails on 10.9.11, read that gotcha before changing
the image.
