# Export Feeds

tvtimes can hand your whole line-up to another player — **Jellyfin, Plex, Emby,
TiviMate, Threadfin** — as one merged **M3U playlist** and **XMLTV guide**.
Every enabled source is combined and de-duplicated, and programme times are
written already corrected for each channel's timezone and per-channel clock
offset, so the downstream guide needs no further fixing.

## Turn it on

1. **Settings → Export feeds → Generate feed links.**
2. Copy the two URLs. They carry a secret token and are shown **once** — rotate
   any time for fresh links (the old ones stop working), or **Disable** to close
   the feeds entirely.

```
https://tv.example.com/api/exports/playlist.m3u?token=…
https://tv.example.com/api/exports/epg.xml?token=…
```

## Wire it up

- **Jellyfin** → *Live TV* → add an **M3U Tuner** with the playlist URL, then an
  **XMLTV** guide source with the EPG URL.
- **Plex** → *Live TV & DVR* → "I have an XMLTV guide".
- **TiviMate** → add playlist (*Xtream/M3U*) → external EPG.

## How it works

- Channels are keyed by their **tvtimes id** in both files, so an East/West pair
  that shares a tvg-id upstream still links to the right guide data downstream.
- The M3U points playback at `…/api/exports/stream/<channel_id>?token=…`, which
  **302-redirects** to the real stream. Xtream credentials are rebuilt on the
  server and never appear in the file.
- **Stalker portal** channels appear in the exported guide but don't play
  through the export yet.
- The routes are token-gated (matched against the token's sha256) and
  rate-limited (30/min). Nothing to configure server-side; expose them through
  the same proxy as the rest of the app.

## Security

Anyone with a link can read your line-up and stream through it — **treat the
URLs as passwords.** Rotating invalidates the previous token immediately.
