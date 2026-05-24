# Deployment

Auralis is designed to run on a single small VPS (~1 vCPU, ~2 GB RAM is
enough) behind nginx + Let's Encrypt. This page describes the deploy
pattern; the operational binding to a specific host stays in the
operator's private notes — not in this public repository.

Public production instance: <https://auralis.fasl-work.com>.

## Production topology

```
                         ┌────────────────────────────────────────┐
internet ───── HTTPS ────→ nginx :443 (TLS, gzip, immutable cache)
                         │   ↓
                         │   /assets/*  →  filesystem static (Vite hashed assets)
                         │   /audio/*   →  proxy_pass :8104 (FastAPI streams audio)
                         │   else       →  proxy_pass :8104 (FastAPI serves API + SPA fallback)
                         └────────────────────────────────────────┘
                                         ↓
                              uvicorn @ 127.0.0.1:8104
                              systemd unit (one per app)
                              workers=2, --proxy-headers
                                         ↓
                              <app-dir>/
                                  data/manifest.json
                                  data/embeddings/<id>.json
                                  data/sounds/<cat>/<id>.{ogg,oga}
                                  frontend/dist/
                                  .venv/  (~30 MB; no librosa/TF)
```

The data pipeline (librosa, scikit-learn, umap-learn, optionally
CREPE + tensorflow + tensorflow-hub + transformers/torch for CLAP)
**does not run on the VPS**. The pipeline runs on the developer
workstation; its output (`data/manifest.json` + `data/embeddings/*.json` +
`data/sounds/*`) is committed to the repo and `git pull`ed during
deploy. This keeps the production venv lean (~30 MB) instead of the
~1.4 GB it would balloon to with the ML deps.

## What goes where on the host

| Path on host | Purpose |
|---|---|
| `<app-dir>/` | The cloned repository |
| `<app-dir>/.venv` | Backend Python virtualenv (~30 MB) |
| `<app-dir>/frontend/dist/` | Built React SPA |
| `<app-dir>/data/` | Audio + manifest + per-clip embeddings (committed) |
| `/etc/<app-name>.env` | Per-app environment file (chmod 600) |
| `/etc/systemd/system/<app-name>.service` | systemd unit |
| `/etc/nginx/sites-enabled/<domain>.conf` | nginx vhost |
| `/etc/letsencrypt/live/<domain>/` | TLS cert |

Pick `<app-dir>`, `<app-name>`, `<domain>` to suit your conventions —
the deploy scripts in the repo accept them via environment variables.

## First-time setup

The runbook lives in
[`deploy/setup.sh`](https://github.com/fsantibanezleal/CAOS_6D_Sounds/blob/main/deploy/setup.sh).
Run it once on a fresh VPS as root. It is idempotent — re-running is
safe but not normally needed. It:

1. Clones the repo to the app directory
2. Creates the Python venv + installs runtime deps from `requirements.txt`
3. Runs `pnpm install + pnpm build` to produce the frontend bundle
4. Writes the per-app environment file
5. Installs the systemd unit
6. Configures nginx (pre-TLS), reloads
7. Requests the Let's Encrypt cert via `certbot --nginx`
8. Installs the hardened HTTPS vhost
9. Runs smoke checks against `/health`

> **First-time only**: step 7 needs `MAINTAINER_EMAIL` exported in the
> shell so Let's Encrypt has an address for renewal/expiry notices, e.g.
> `MAINTAINER_EMAIL=you@example.com bash deploy/setup.sh`. The script
> aborts early with a clear error if the variable is missing, but only
> when there's no cert yet — subsequent runs skip the certbot block
> entirely and don't require the variable.

## Standard redeploy (after merging to `main`)

One ssh + one bash invocation:

```bash
ssh -i <your-deploy-key> <user>@<host> \
  'bash <app-dir>/deploy/update.sh'
```

[`deploy/update.sh`](https://github.com/fsantibanezleal/CAOS_6D_Sounds/blob/main/deploy/update.sh)
does:

1. `git fetch && git checkout main && git pull --ff-only`
2. `pip install --quiet --upgrade -r requirements.txt`
3. `pnpm install + NODE_OPTIONS=--max-old-space-size=2048 pnpm build`
4. `systemctl restart <app-name>`
5. `systemctl is-active <app-name>` → must print `active`

The frontend build is capped at 2 GB heap because Vite can spike to
~600 MB resident and small VPSes don't have headroom; without the cap
a build under memory pressure can starve other services.

## systemd unit (template)

```ini
[Unit]
Description=Auralis (6D audio visualization — FastAPI)
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=<run-as>
Group=<run-as>
WorkingDirectory=<app-dir>
EnvironmentFile=-/etc/<app-name>.env
ExecStart=<app-dir>/.venv/bin/uvicorn app.main:app \
  --host 127.0.0.1 --port 8104 --workers 2 \
  --proxy-headers --forwarded-allow-ips="*"
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

## nginx vhost

* HTTP → HTTPS redirect on port 80.
* TLS 1.2/1.3 only.
* gzip on for text-y mime types (text/*, application/json,
  application/javascript, image/svg+xml).
* `/assets/*` served as filesystem static with `Cache-Control:
  public, max-age=2592000, immutable` (Vite hashes filenames).
* `/audio/*` proxied to `:8104` with a 1-week public cache.
* All other paths proxied to `:8104` (FastAPI handles API + SPA
  fallback).

The full template is in
[`deploy/auralis.fasl-work.com.conf`](https://github.com/fsantibanezleal/CAOS_6D_Sounds/blob/main/deploy/auralis.fasl-work.com.conf).
Customize the `server_name` and certificate paths for your domain.

## Environment file

`/etc/<app-name>.env` (chmod 600, root-owned):

```
APP_ENV=production
APP_HOST=127.0.0.1
APP_PORT=8104
ALLOWED_ORIGINS=https://<your-domain>
FRONTEND_DIST=frontend/dist
DATA_DIR=data
```

## Smoke checks

```bash
curl https://<your-domain>/health
# → ok

curl -fsS https://<your-domain>/api/library \
  | python3 -c "import json,sys;d=json.load(sys.stdin);print(len(d['clips']),'clips')"

curl -fsS -o /tmp/x.ogg \
  https://<your-domain>/audio/synth-pure-tone-440 && file /tmp/x.ogg
# → /tmp/x.ogg: Ogg data, Vorbis audio, mono, 22050 Hz
```

## Logs

```bash
ssh <user>@<host> 'journalctl -u <app-name> -n 100 --no-pager'
ssh <user>@<host> 'tail -f /var/log/nginx/access.log'
```

## TLS

`certbot --nginx` issues the cert; auto-renewed via the system cron
that certbot installs.

```bash
ssh <user>@<host> "certbot certificates 2>/dev/null | grep -A2 <your-domain>"
```

## Restarting

```bash
ssh <user>@<host> 'systemctl restart <app-name> && sleep 2 && systemctl is-active <app-name>'
```

## Failure modes

| Symptom | Likely cause | Fix |
|---|---|---|
| `502 Bad Gateway` | uvicorn crashed | `journalctl -u <app-name> -n 50` then restart |
| `pnpm build` OOMs during deploy | V8 heap > 2 GB | Already mitigated via `NODE_OPTIONS`; if it still fails, `pkill -f vite` and retry |
| HTTPS suddenly fails | Cert expired | `certbot renew` then `nginx -s reload` |
| Disk full during deploy | Embeddings dir grew large | `df -h /` and prune old `data/embeddings/*.json` |

## See also

- [Local development](Local-Development) — make a change before
  shipping
- [API reference](API-Reference) — what's served
- [System architecture](System-Architecture) — bigger picture
