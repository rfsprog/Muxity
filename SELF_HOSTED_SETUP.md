# Self-Hosted Server Setup — GitHub Actions Runner + Docker Compose

This is the setup guide for the home server that will run the Christian
Community App (see `COMMUNITY_APP_PLAN.md`). It covers installing Docker,
registering a self-hosted GitHub Actions runner so pushes to this repo can
deploy directly to your server, and the reverse-proxy/firewall/backup basics
needed before exposing anything to the internet.

Written for Ubuntu/Debian. Adjust package manager commands if you're on a
different distro.

---

## 1. Install Docker

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker "$USER"
# log out and back in for the group change to take effect
docker compose version   # confirm the Compose plugin is present
```

Do **not** run the GitHub Actions runner as root. Create (or use) a
non-root user that's a member of the `docker` group, and run everything
below as that user.

---

## 2. Register a self-hosted runner for this repo

1. In GitHub: this repo → **Settings → Actions → Runners → New self-hosted
   runner**. Copy the registration token shown (it's single-use and expires
   quickly).
2. On the server:

   ```bash
   mkdir -p ~/actions-runner && cd ~/actions-runner
   curl -o actions-runner-linux-x64.tar.gz -L \
     https://github.com/actions/runner/releases/latest/download/actions-runner-linux-x64-<version>.tar.gz
   tar xzf ./actions-runner-linux-x64.tar.gz

   ./config.sh --url https://github.com/rfsprog/muxity \
     --token <TOKEN_FROM_STEP_1> \
     --name home-server \
     --labels self-hosted,community-app \
     --work _work
   ```

   Use the exact download URL and version GitHub shows you on the "New
   self-hosted runner" page — it changes over time.

3. Install it as a systemd service so it survives reboots and crashes:

   ```bash
   sudo ./svc.sh install
   sudo ./svc.sh start
   sudo ./svc.sh status
   ```

4. Back in GitHub, the runner should show as **Idle** under Settings →
   Actions → Runners.

**Scope note:** register this runner against the repo, not the whole
GitHub organization/account, so a compromised workflow can't reach other
repos' secrets or runners. Only workflows with `runs-on:` labels matching
`self-hosted, community-app` will land on this machine — don't add those
labels to workflows you don't want executing on your home server.

---

## 3. Prepare the deploy directory

```bash
sudo mkdir -p /opt/community-app
sudo chown "$USER":"$USER" /opt/community-app
cd /opt/community-app
```

Create `.env` here with real secrets (DB password, JWT signing key, SMTP
credentials, etc.) once they exist. This file is server-local only —
**never commit it to git**. Add a matching `.env.example` (safe to commit)
to the repo once the app's actual environment variables are defined in
Phase 1/2 of `COMMUNITY_APP_PLAN.md`.

The `docker-compose.yml` that the deploy workflow pulls and runs will live
in this directory too, referencing the GHCR images built by CI (see
`COMMUNITY_APP_PLAN.md` → Deployment Track → D2). A minimal skeleton, filled
in once services exist:

```yaml
services:
  api:
    image: ghcr.io/rfsprog/community-app-api:latest
    restart: unless-stopped
    env_file: .env
    depends_on: [db]

  db:
    image: postgres:16
    restart: unless-stopped
    env_file: .env
    volumes:
      - db-data:/var/lib/postgresql/data

  caddy:
    image: caddy:2
    restart: unless-stopped
    ports: ["80:80", "443:443"]
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
      - caddy-data:/data

volumes:
  db-data:
  caddy-data:
```

---

## 4. Reverse proxy + automatic TLS

Caddy gets you HTTPS with zero manual certificate handling. Example
`Caddyfile` in `/opt/community-app/`:

```
church-app.yourdomain.com {
    reverse_proxy api:8080
}
```

Point your domain's DNS `A` record at your home IP (or use a dynamic DNS
provider if your ISP doesn't give you a static IP), and forward ports
80 and 443 from your router to this server. Caddy handles the Let's
Encrypt certificate issuance and renewal automatically as long as 80/443
are reachable from the internet.

---

## 5. Firewall

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow from 192.168.0.0/24 to any port 22   # SSH: LAN only — adjust to your subnet
sudo ufw enable
```

Do not expose the Docker daemon socket, Postgres port, or SSH to the
public internet. Only 80/443 should be reachable from outside your LAN.

---

## 6. Test the runner

Trigger the deploy workflow manually once it exists
(`workflow_dispatch` in `.github/workflows/community-app-deploy.yml`) and
confirm the job picks up on this runner (check Settings → Actions →
Runners, or watch the job log show the runner's hostname).

---

## 7. Backups

```bash
# /etc/cron.daily/community-app-backup (make executable)
#!/bin/sh
docker exec community-app-db-1 pg_dump -U postgres community_app \
  | gzip > /opt/backups/community-app-$(date +%F).sql.gz
find /opt/backups -name '*.sql.gz' -mtime +14 -delete
```

Copy `/opt/backups` offsite on a schedule (rsync to another machine, a
cloud storage bucket, whatever you already use) — a home server has no
built-in redundancy, so this is the only thing standing between a disk
failure and losing all church data.

---

## Security notes

- Runner scoped to this repo only (step 2) — reduces blast radius if a
  workflow or dependency is ever compromised.
- `.env` and any file containing real secrets must be in `.gitignore` and
  never committed, including in example/debug commits.
- Keep the host OS and Docker itself patched — `unattended-upgrades` (Ubuntu)
  is a reasonable default for security patches on a server you don't check
  daily.
- Rotate the JWT signing key / DB password if you ever suspect the `.env`
  file was exposed (e.g. accidentally committed, or a backup left somewhere
  public).
