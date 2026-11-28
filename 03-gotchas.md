# 3. Stream gotchas

## TorrServer search returns nothing

Prowlarr has no enabled torrent indexers, or the bridge has not synced yet.
The sync runs every 60 seconds and prints `torznab indexers: N`. A host of
`127.0.0.1` inside a TorrServer container is the container itself, so the
Torznab URL has to be the Compose name `prowlarr`.

## The stream stalls

This client is uploading while you watch. An upload limit of 0 starves peers
and the video stops. Give it some upload. Transmission's download-only
`ratio-limit=0` is a different program and does not apply.

## Playback starts late

The player waits until the file header and the first pieces exist. A large
remux on a slow link sits on buffering. Pick a release the TV can direct-play.
Do not send this stream through Jellyfin transcode.

## FlareSolverr

1337x queries go out through the proxy in [chapter 5](https://github.com/Hi5808/media-center-guide/blob/master/docs/05-prowlarr.md). Leave
port **8191** on the Tailscale address only. A slow search (20–40 s) is the
solver, not a hung bridge. Other indexers in the same Prowlarr search are not
delayed by it except that Prowlarr waits for the set.

## Players

| Player | How |
|---|---|
| Browser | Open the play URL from the bridge page |
| VLC | Media → Open Network Stream → that URL |
| Kodi | The same URL as a file |

The bridge page is `http://<TAILSCALE_IP>:8765/`.
