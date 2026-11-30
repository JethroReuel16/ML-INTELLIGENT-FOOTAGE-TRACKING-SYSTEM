# Deploying on a VPS

This guide puts the ML Footage Tracking System on a single Linux server with
HTTPS. Everything runs in Docker:

```
Internet ──443──▶ Caddy (HTTPS) ──┬─ /api/*, /health* ─▶ backend :8000 ─▶ PostgreSQL
                                  └─ everything else ──▶ frontend :3000
```

Only ports 22, 80 and 443 are open to the internet. The database, API and web
console are reachable only through Caddy.

Allow about an hour. The commands assume **Ubuntu 24.04** and a domain you
control (for example `footage.example.org`).

---

## 1. Choose a server

Searches run on the CPU unless the server has an NVIDIA GPU.

| | Minimum | Recommended |
| --- | --- | --- |
| CPU | 4 vCPU | 8 vCPU |
| RAM | 8 GB | 16 GB |
| Disk | 60 GB SSD | 100 GB+ (footage, uploads and evidence grow over time) |

The ML models need about 3 GB of RAM once loaded. Each search also holds the
video being analysed. With less than 8 GB the server is likely to run out of
memory.

> **CCTV cameras:** A VPS is on the public internet, so it cannot see cameras
> on your office or home network (`192.168.x.x`). To search live RTSP cameras,
> connect the VPS to that network with a VPN such as
> [Tailscale](https://tailscale.com) or WireGuard. Uploading recorded footage
> works without one.

## 2. Point your domain at the server

At your DNS provider, create an **A record** for your chosen name (for example
`footage.example.org`) pointing to the server's public IPv4 address. If the
server has IPv6, add an **AAAA record** too.

Check it before continuing. The output must show the server's IP:

```bash
dig +short footage.example.org
```

HTTPS certificates can only be issued once this resolves.

## 3. Prepare the server

Log in as root (or a sudo user) and run:

```bash
# Updates and basic tools
apt update && apt -y upgrade
apt -y install git ufw

# A non-root user to run the app
adduser --disabled-password --gecos "" mlft
usermod -aG sudo mlft
mkdir -p /home/mlft/.ssh && cp ~/.ssh/authorized_keys /home/mlft/.ssh/
chown -R mlft:mlft /home/mlft/.ssh

# Firewall: SSH and web only
ufw allow OpenSSH
ufw allow 80/tcp
ufw allow 443/tcp
ufw allow 443/udp
ufw --force enable

# Docker (official install script) and the Compose plugin
curl -fsSL https://get.docker.com | sh
usermod -aG docker mlft
```

If the server has 8 GB of RAM or less, add swap as a safety net against
out-of-memory crashes:

```bash
fallocate -l 4G /swapfile && chmod 600 /swapfile
mkswap /swapfile && swapon /swapfile
echo '/swapfile none swap sw 0 0' >> /etc/fstab
```

Log out, then log back in as `mlft`:

```bash
ssh mlft@your-server-ip
docker compose version     # must be v2.24 or newer
```

## 4. Get the code

```bash
sudo mkdir -p /opt/mlft && sudo chown mlft:mlft /opt/mlft
git clone https://github.com/JethroReuel16/ML-INTELLIGENT-FOOTAGE-TRACKING-SYSTEM.git /opt/mlft
cd /opt/mlft
```

## 5. Configure

```bash
cp .env.example .env
openssl rand -base64 32      # copy the output: it becomes the database password
nano .env
```

Set these values, replacing `footage.example.org` with your domain:

```ini
POSTGRES_PASSWORD=<the random value from openssl>

SITE_DOMAIN=footage.example.org
PUBLIC_WEB_URL=https://footage.example.org
PUBLIC_API_URL=https://footage.example.org
COOKIE_SECURE=true

FOOTAGE_DIR=/srv/footage
DETECTOR_DEVICE=cpu
```

- `PUBLIC_WEB_URL` and `PUBLIC_API_URL` are the **same** address. Caddy
  routes `/api` to the backend, so the browser treats everything as one
  site.
- `PUBLIC_API_URL` is built into the web console. If you change it later, run
  the `up --build` command in step 6 again.
- Leave `COOKIE_DOMAIN` unset.

Then protect the file:

```bash
chmod 600 .env
```

### Footage folder (optional)

This is only needed if you want "local file" video sources: recordings that
are already on the server rather than uploaded through the browser.

```bash
sudo mkdir -p /srv/footage
sudo chmod 755 /srv/footage
```

Copy recordings into it, for example with `scp` or `rsync`. The app reads it
read-only as `/footage`, so a source path looks like
`/footage/gate/2026-11-30.mp4`. Files must be readable by other users
(`chmod 644`).

## 6. Start it

```bash
cd /opt/mlft
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d --build
```

The first build takes 10–20 minutes: it installs PyTorch and builds the web
console. On the first start the backend also downloads about 1 GB of model
weights. Follow the progress with:

```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml logs -f backend
```

Stop following the logs with `Ctrl+C`; the app keeps running.

To avoid repeating the two `-f` options, add this line to `~/.bashrc` (it
lets every later `docker compose` command pick up both files):

```bash
echo 'export COMPOSE_FILE=docker-compose.yml:docker-compose.prod.yml' >> ~/.bashrc
source ~/.bashrc
```

The rest of this guide assumes you did.

## 7. Check it's healthy

```bash
docker compose ps                                   # every service "running" / "healthy"
curl -s https://footage.example.org/health          # {"status":"healthy",...}
curl -s https://footage.example.org/health/ready    # database "ok", ml "state": "ready"
```

`ml.state` shows `loading` for a few minutes after start-up while the models
load into memory. It should end as `ready` with `"detector": "yoloe"`.

If the HTTPS check fails, look at `docker compose logs caddy`. The usual cause
is DNS not pointing at the server yet, or ports 80/443 blocked by the
provider's own firewall. Some providers (AWS, Oracle, Hetzner Cloud) have
one; open the ports there too.

## 8. Create the first account

Self-registration is off in production. Create investigator accounts on the
server:

```bash
docker compose exec backend python /app/backend/manage.py create-user \
  --email you@example.org --name "Your Name"
```

The command asks for the password twice; it never appears on screen or in
shell history. Then open `https://footage.example.org` and sign in.

Other account commands:

```bash
docker compose exec backend python /app/backend/manage.py list-users
docker compose exec backend python /app/backend/manage.py set-active --email someone@example.org --inactive
```

`--inactive` disables the account and signs it out everywhere. Run the same
command without `--inactive` to re-enable it.

---

## Updating to a new version

```bash
cd /opt/mlft
git pull
docker compose up -d --build
```

Database migrations run automatically when the backend starts. Data, models
and certificates live in Docker volumes and survive rebuilds.

## Backups

Two things hold data that cannot be rebuilt:

| Volume | Contents |
| --- | --- |
| `mlft_db-data` | Accounts, searches, sources, results |
| `mlft_backend-data` | Uploaded videos, evidence images, model weights |

(The volume prefix is the folder name, `mlft`.) Create a backup script:

```bash
sudo mkdir -p /var/backups/mlft && sudo chown mlft:mlft /var/backups/mlft
cat > ~/backup.sh <<'EOF'
#!/bin/sh
set -e
cd /opt/mlft
export COMPOSE_FILE=docker-compose.yml:docker-compose.prod.yml
STAMP=$(date +%F)
OUT=/var/backups/mlft
docker compose exec -T db sh -c 'pg_dump -U "$POSTGRES_USER" -Fc "$POSTGRES_DB"' > "$OUT/db-$STAMP.dump"
docker run --rm -v mlft_backend-data:/data:ro -v "$OUT":/out alpine \
  tar czf "/out/files-$STAMP.tar.gz" --exclude=./models -C /data .
find "$OUT" -type f -mtime +14 -delete      # keep two weeks
EOF
chmod +x ~/backup.sh
(crontab -l 2>/dev/null; echo "30 2 * * * $HOME/backup.sh") | crontab -
```

This runs every night at 02:30. Model weights are skipped because they
download again automatically.

**Copy the backups off the server as well**, for example with `rclone` to
object storage. A backup on the same disk does not survive the server being
lost.

To restore the database:

```bash
docker compose exec -T db sh -c 'pg_restore -U "$POSTGRES_USER" -d "$POSTGRES_DB" --clean --if-exists' \
  < /var/backups/mlft/db-YYYY-MM-DD.dump
```

## Everyday operations

| Task | Command |
| --- | --- |
| Status | `docker compose ps` |
| Logs | `docker compose logs -f backend` (or `frontend`, `caddy`, `db`) |
| Restart | `docker compose restart backend` |
| Stop / start | `docker compose down` / `docker compose up -d` |
| Disk usage | `df -h` and `docker system df` |
| Free old images after updates | `docker image prune -f` |

`docker compose down` keeps all data. **Never** add `-v` unless you intend
to delete the database and all evidence.

Uploaded footage accumulates. Deleting a search in the web console removes
its video and evidence from disk.

## Troubleshooting

| Symptom | Likely cause / fix |
| --- | --- |
| Sign-in works, then you're immediately signed out | `PUBLIC_WEB_URL`/`PUBLIC_API_URL` differ from the address in the browser, or `COOKIE_SECURE=true` without HTTPS. Fix `.env` and run `docker compose up -d --build`. |
| "Too many sign-in attempts" | Brute-force protection: wait 15 minutes. |
| `/health/ready` shows `"fallback": true` | The YOLOE model didn't download. Check `docker compose logs backend` and that the server can reach `github.com` and `huggingface.co`, then restart the backend. |
| Backend restarts repeatedly / "Killed" in logs | Out of memory. Add swap (step 3) or a bigger server. |
| "This path is outside the folders the server is allowed to read" | Local sources must be under `/footage/...` (the `FOOTAGE_DIR` on the host). |
| RTSP camera "cannot connect" | The VPS can't reach the camera's network. See the note in step 1. |
| Searches are slow | They run on the CPU. Use a larger "Frame interval" in the search's advanced settings, or a GPU server (below). |

## Optional: NVIDIA GPU

On a GPU server:

1. Install the NVIDIA driver and the
   [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html).
2. Build the backend with CUDA PyTorch and give it the GPU. Create
   `docker-compose.gpu.yml`:

   ```yaml
   services:
     backend:
       build:
         args:
           TORCH_INDEX: https://download.pytorch.org/whl/cu128
       deploy:
         resources:
           reservations:
             devices:
               - driver: nvidia
                 count: all
                 capabilities: [gpu]
   ```

3. Set `DETECTOR_DEVICE=cuda` in `.env`, and add the file to `COMPOSE_FILE`:
   `docker-compose.yml:docker-compose.prod.yml:docker-compose.gpu.yml`.
4. Run `docker compose up -d --build`. In `/health/ready`, check that the
   device is `cuda`.

If the GPU is unavailable at runtime, searches fall back to the CPU. The
results page then shows a notice saying so.
