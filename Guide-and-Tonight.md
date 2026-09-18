# Guide and Tonight

## Tonight (the landing view)

You land on **`/`** — the Tonight dashboard:

- **On now** — a card for every channel currently broadcasting, with the title
  on air and what's on next.
- **Films on soon** — films starting in the next few hours.
- **Top rated this week** — the highest TMDB-rated films across the coming week
  (needs [[Enrichment (TMDB)]] connected; hidden otherwise).

Every card opens the **programme panel**, where you can set a reminder or watch
the title (see [[Search Watchlist and Reminders]]), or press **Play** to open
that channel in your device's default media player (see
[[Export Feeds|Export-Feeds#play-one-channel-externally]]).

A row that runs off screen gets **`‹` `›`** buttons in its heading to page it
along. You won't need them with a mouse, but they're how a TV remote reaches it
(see [On a Fire TV Stick](#on-a-fire-tv-stick)).

## The Guide

The full grid is at **`/guide`** (the **Guide** nav item).

- **Desktop:** a virtualised grid with a live magenta "now" line, genre-coloured
  cells, and programme labels that stay pinned as you scroll through a long
  film.
- **Phone:** a single-channel agenda: pick the channel from the row of chips
  along the top, then scroll down through its programmes.
- **Controls:** date navigation, a source filter, a channel-group filter, and a
  channel search box.
- **Time:** `‹` `›` step a day, `«` `»` step three hours, **Now** jumps back
  to the current time.
- **Keyboard:** arrow keys move the focus cell, PgUp/PgDn jump eight channels,
  `Home` jumps to now. Full ARIA grid semantics; `prefers-reduced-motion` is
  respected.
- **Paging channels:** when the list is longer than the screen, **`▲` `▼`** in
  the grid's **Channel** corner page it a screenful at a time.

Click any cell (or Tonight card, or search result) to open the programme panel —
synopsis, genres, and when [[Enrichment (TMDB)]] is connected a backdrop,
title-logo, ★ rating, director and top cast.

## On a Fire TV Stick

Open tvtimes in the built-in **Silk** browser. Silk's remote drives an
on-screen cursor, and that cursor can only scroll the page as a whole. The
guide grid and the Tonight rows scroll inside their own boxes, so the cursor
can't move them. Use the buttons instead: **`▲` `▼`** in the guide's Channel
corner (new in v1.1.0), **`‹` `›`** on a Tonight row, and **`«` `»`** or
**Now** to move through time. **Play** hands the channel to your installed
player (MX Player Pro works well).

## Installable

tvtimes is a PWA: install it from the browser for an app window and an offline
shell. New versions surface an in-app **"Reload"** prompt rather than reloading
under you.
