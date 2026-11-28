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
| Browser | Play inside TorrServer. The engine decides who decodes. |
| VLC | Media → Open Network Stream → the raw stream URL |
| Kodi | The same URL as a file |

VLC and Kodi decode on the device that is playing. The server only sends pieces. A TV or board that can direct-play HEVC spends no server CPU on video.

The in-page player is different, and this is the hardware split:

| Browser | Engine | Who decodes |
|---|---|---|
| Every browser on iOS, and Safari on a Mac | Apple's video element. It plays HLS itself and it plays HEVC. | The phone or the Mac |
| Chrome, Edge, Firefox, and the rest, on a PC or Android | A script player. It cannot play the playlist by itself, and it cannot carry HEVC. | The server turns the video into H.264 Baseline and the audio into AAC, then the browser decodes that |

Chrome on an iPhone is the Apple row. iOS does not run Chrome's engine. Chrome on Android or a PC is the script-player row, even when that device's chip supports HEVC.

One viewer in the second row is a live transcode on the TorrServer machine. Several of those viewers stack. Size that machine for those sessions. An Orange Pi or Rock 5 playing the file itself, through VLC or Kodi, does not add that load.
