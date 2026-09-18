# Upgrades and Backups

## Upgrading

```sh
docker compose pull
docker compose up -d --force-recreate
```

Migrations run automatically: the `web` container runs `alembic upgrade head` on
start before serving, and the worker waits for it. `--force-recreate` makes the
running containers actually move onto the freshly pulled image — a bare
`up -d` sometimes reports "Running" and does nothing.

An open browser tab shows a **"new version available — Reload"** prompt rather
than reloading under you.

### Pin a version

Versions are semantic from 1.0.0 on, so the image tag you pin decides how far
an upgrade carries you. Set it in `.env`:

```sh
TVTIMES_IMAGE=issinoho1969/tvtimes:1
```

| Image tag | Carries you to |
|---|---|
| `issinoho1969/tvtimes:1` | **recommended**: every backward-compatible release, stopping at the first that needs your attention |
| `issinoho1969/tvtimes:1.1` | that line only: fixes, no new features |
| `issinoho1969/tvtimes:1.1.0` | one exact build, forever |
| `issinoho1969/tvtimes:latest` | whatever is newest, breaking changes included |

A major release never reaches `:1` by itself, which is the point of pinning
it. Its git tag message and the release notes say what you have to do before
moving to it.

> **No leading `v`.** The git tag is `v1.1.0`; the *image* tag it publishes is
> `1.1.0`. `issinoho1969/tvtimes:v1.1.0` doesn't exist and a pull fails with
> "manifest unknown".

Releases and their notes: <https://github.com/issinoho/tvtimes/releases>.

## What to back up

Three named volumes hold everything:

| Volume | Contents | If lost |
|---|---|---|
| `tvtimes_pgdata` | Postgres — accounts, sources, guide data, watchlist | everything is gone |
| `tvtimes_secrets` | the generated signing / encryption keys | every stored credential + TOTP secret is unreadable, all sessions drop |
| `tvtimes_redisdata` | queue + caches | nothing — safe to lose |

**Back up `tvtimes_secrets` and `tvtimes_pgdata`.** Redis is disposable.

### Postgres dump

```sh
docker compose exec db pg_dump -U tvtimes tvtimes | gzip > tvtimes-$(date +%F).sql.gz
```

### Restore

Restore `tvtimes_secrets` first (or supply the same `TVTIMES_ENCRYPTION_KEY` /
`TVTIMES_JWT_PRIVATE_KEY_PEM` via the environment), then load the Postgres dump
into a fresh `db` container before starting `tvtimes`.
