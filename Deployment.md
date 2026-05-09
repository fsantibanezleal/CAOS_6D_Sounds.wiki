# Deployment

Auralis runs on a single Hetzner Cloud VPS (`hetzner-fasl-prod`,
IP `91.99.199.70`) on internal port `127.0.0.1:8104`, fronted by
nginx with a Let's Encrypt TLS cert.

Public URL: <https://auralis.fasl-work.com>.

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
                              systemd unit fasl-auralis
                              workers=2, --proxy-headers
                                         ↓
                              /opt/fasl-apps/CAOS_6D_Sounds/
                                  data/manifest.json
                                  data/embeddings/<id>.json
                                  data/sounds/<cat>/<id>.{ogg,oga}
                                  frontend/dist/
                                  .venv/  (~30 MB; no librosa/TF)
```

## What runs where

| Path | Purpose |
|---|---|
| `/opt/fasl-apps/CAOS_6D_Sounds/` | App directory (cloned repo) |
| `/opt/fasl-apps/CAOS_6D_Sounds/.venv` | Backend venv (~30 MB) |
| `/opt/fasl-apps/CAOS_6D_Sounds/frontend/dist/` | Built React SPA |
| `/opt/fasl-apps/CAOS_6D_Sounds/data/` | Audio + manifest + embeddings |
| `/etc/fasl-auralis.env` | Per-app environment file (chmod 600) |
| `/etc/systemd/system/fasl-auralis.service` | systemd unit |
| `/etc/nginx/sites-enabled/auralis.fasl-work.com.conf` | nginx vhost |
| `/etc/letsencrypt/live/auralis.fasl-work.com/` | TLS cert |

The data pipeline (librosa, scikit-learn, umap-learn, optionally
CREPE + tensorflow + tensorflow-hub) **does not run on the VPS**.
The pipeline runs on Felipe's workstation; its output is committed
to the repo and `git pull`ed during deploy.

## First-time setup

Already done. The runbook lives at
[`deploy/setup.sh`](https://github.com/fsantibanezleal/CAOS_6D_Sounds/blob/main/deploy/setup.sh).
Re-running it is safe but not normally needed. It:

1. clones the repo to `/opt/fasl-apps/CAOS_6D_Sounds/`
2. creates the Python venv + installs runtime deps
3. runs `pnpm install + pnpm build` for the frontend
4. writes `/etc/fasl-auralis.env`
5. installs the systemd unit
6. configures nginx (pre-TLS), reloads
7. requests the Let's Encrypt cert via `certbot --nginx`
8. installs the hardened HTTPS vhost
9. runs smoke checks against `/health`

> **First-time only**: step 7 needs `MAINTAINER_EMAIL` exported in the
> shell so Let's Encrypt has an address for renewal/expiry notices, e.g.
> `MAINTAINER_EMAIL=you@example.com bash deploy/setup.sh`. The script
> aborts early with a clear error if the variable is missing, but only
> when there's no cert yet — subsequent runs skip the certbot block
> entirely and don't require the variable.

## Standard redeploy (after merging to `main`)

The deploy is one ssh + one bash invocation:

```bash
# Convert the SSH key from CRLF to LF (Windows quirk)
tr -d '\r' < credentials/general/ssh/hetzner_fasl_prod > /tmp/hetzner_lf
chmod 600 /tmp/hetzner_lf

ssh -i /tmp/hetzner_lf root@91.99.199.70 \
  'bash /opt/fasl-apps/CAOS_6D_Sounds/deploy/update.sh'

rm -f /tmp/hetzner_lf
```

[`deploy/update.sh`](https://github.com/fsantibanezleal/CAOS_6D_Sounds/blob/main/deploy/update.sh)
does:

1. `git fetch && git checkout main && git pull --ff-only`
2. `pip install --quiet --upgrade -r requirements.txt`
3. `pnpm install + NODE_OPTIONS=--max-old-space-size=2048 pnpm build`
4. `systemctl restart fasl-auralis`
5. `systemctl is-active fasl-auralis` → must print `active`

The frontend build runs with a 2 GB V8 cap because the VPS has only
3.7 GB RAM and runs ~16 services; without the cap, a Vite build
could starve other services and spike load average.

## systemd unit

`/etc/systemd/system/fasl-auralis.service`:

```ini
[Unit]
Description=FASL auralis (6D audio visualization — FastAPI)
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=root
Group=root
WorkingDirectory=/opt/fasl-apps/CAOS_6D_Sounds
EnvironmentFile=-/etc/fasl-auralis.env
ExecStart=/opt/fasl-apps/CAOS_6D_Sounds/.venv/bin/uvicorn app.main:app \
  --host 127.0.0.1 --port 8104 --workers 2 \
  --proxy-headers --forwarded-allow-ips="*"
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

## nginx vhost

`/etc/nginx/sites-enabled/auralis.fasl-work.com.conf`:

* HTTP → HTTPS redirect on port 80.
* TLS 1.2/1.3 only.
* gzip on for text-y mime types (text/*, application/json,
  application/javascript, image/svg+xml).
* `/assets/*` served as filesystem static with `Cache-Control:
  public, max-age=2592000, immutable` (Vite hashes filenames).
* `/audio/*` proxied to `:8104` with a 1-week public cache.
* All other paths proxied to `:8104` (FastAPI handles API + SPA
  fallback).

The full file is in
[`deploy/auralis.fasl-work.com.conf`](https://github.com/fsantibanezleal/CAOS_6D_Sounds/blob/main/deploy/auralis.fasl-work.com.conf).

## Environment file

`/etc/fasl-auralis.env` (chmod 600, root-owned):

```
APP_ENV=production
APP_HOST=127.0.0.1
APP_PORT=8104
ALLOWED_ORIGINS=https://auralis.fasl-work.com
FRONTEND_DIST=frontend/dist
DATA_DIR=data
```

## Smoke checks

```bash
curl https://auralis.fasl-work.com/health
# → ok

curl -fsS https://auralis.fasl-work.com/api/library \
  | python3 -c "import json,sys;d=json.load(sys.stdin);print(len(d['clips']),'clips')"
# → 67 clips

curl -fsS -o /tmp/x.ogg \
  https://auralis.fasl-work.com/audio/synth-pure-tone-440 && file /tmp/x.ogg
# → /tmp/x.ogg: Ogg data, Vorbis audio, mono, 22050 Hz
```

## Logs

```bash
ssh -i /tmp/hetzner_lf root@91.99.199.70 \
  'journalctl -u fasl-auralis -n 100 --no-pager'

ssh -i /tmp/hetzner_lf root@91.99.199.70 \
  'tail -f /var/log/nginx/access.log'
```

## TLS

`certbot --nginx` was used to issue the cert; auto-renewed via cron.
Check expiry:

```bash
ssh -i /tmp/hetzner_lf root@91.99.199.70 \
  "certbot certificates 2>/dev/null | grep -A2 auralis"
```

## Restarting

```bash
ssh -i /tmp/hetzner_lf root@91.99.199.70 \
  'systemctl restart fasl-auralis && sleep 2 && systemctl is-active fasl-auralis'
```

## Failure modes

| Symptom | Likely cause | Fix |
|---|---|---|
| `502 Bad Gateway` | uvicorn crashed | `journalctl -u fasl-auralis -n 50` then restart |
| `pnpm build` OOMs during deploy | V8 heap > 2 GB | Already mitigated via `NODE_OPTIONS`; if it still fails, `pkill -f "vite"` and retry |
| HTTPS suddenly fails | Cert expired | `certbot renew` then `nginx -s reload` |
| Disk full during deploy | Embeddings dir grew large | `df -h /` and prune old `data/embeddings/*.json` |

## Port allocation (live snapshot)

The Hetzner VPS reserves `127.0.0.1:8000–8199` for FASL apps. Auralis
sits at `:8104`. Adjacent neighbours: `:8103` minepile, `:8105`
lda-hsi, `:8106+` free. Authoritative ledger lives in the private
CAOS_MANAGE repo at
`infrastructure/vps/hetzner-fasl-prod/README.md`.

## See also

- [Local development](Local-Development) — make a change before
  shipping
- [API reference](API-Reference) — what's served
- [System architecture](System-Architecture) — bigger picture
