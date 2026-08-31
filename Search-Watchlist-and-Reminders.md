# Search, Watchlist and Reminders

## Search

The **Search** page matches programme **titles and sub-titles** across every
channel for roughly the next two weeks, case-insensitive, earliest airing first.
Toggle **Films only** to narrow it. Each result opens the programme panel.

## Watchlist

From any programme panel — reached from a Tonight card, a search result or a
guide cell — you get two toggles:

- **Remind me** — this specific airing (channel + start time).
- **Watch this title** — *every* future airing whose title matches, on any
  channel.

Both appear on the **Watchlist** page, where a title watch shows its next
upcoming match. Remove an item there or by toggling it off in the panel. The
watchlist is per user, so a shared household account can have one each.

## Reminders

A background job runs every 5 minutes. For each watchlist item whose airing is
about to start, it emails you **~15 minutes before**, to your **verified**
account address, then records that it sent — so a title watch never
double-emails the same broadcast. Unverified accounts are skipped.

Delivery uses the same mailer as verification links, which is **fail-open**: if
your provider errors, the message body (with all the details) is written to the
worker log and the job moves on. With `TVTIMES_EMAIL_PROVIDER=console` the
reminder is *only* logged — set a real provider ([[Email]]) if you want
reminders to actually arrive.

> Delivery is email only today. The design is channel-agnostic, so web push is a
> possible future addition.
