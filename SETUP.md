# Lab Web App Server — Setup

Target: existing Proxmox LXC (currently hosting the project tracker). Goal: Docker +
Nginx Proxy Manager (NPM) fronting a landing page and, over time, each web app as
its own compose service.

## 1. LXC prerequisites (do this in Proxmox first, not inside the container)

Docker needs nesting and a few kernel features that are off by default in an
unprivileged LXC.

On the Proxmox host:

```bash
# Edit the container config (replace 101 with your CTID)
nano /etc/pve/lxc/101.conf
```

Add/confirm these lines:

```
features: nesting=1,keyctl=1
```

If the container is privileged already, nesting=1 is usually enough. If it's
unprivileged (recommended to keep it that way), nesting=1,keyctl=1 is the
minimum; some kernels also need:

```
lxc.apparmor.profile: unconfined
```

(Only add the apparmor line if Docker fails to start after nesting/keyctl —
try without it first.)

Restart the container after editing:

```bash
pct stop 101 && pct start 101
```

## 2. Install Docker inside the LXC

Debian/Ubuntu base assumed — adjust if yours differs.

```bash
apt update && apt install -y ca-certificates curl gnupg

install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
chmod a+r /etc/apt/keyrings/docker.asc

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  tee /etc/apt/sources.list.d/docker.list > /dev/null

apt update
apt install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
```

Verify:

```bash
docker --version
docker compose version
docker run hello-world
```

If `hello-world` fails with a cgroup/overlay error, that's the nesting flag —
go back to step 1.

## 3. Clone this repo onto the LXC

```bash
cd /opt
git clone https://github.com/PSEngineering-VN/ps-tools-frontend.git
cd ps-tools-frontend
```

## 4. Bring up the stack

```bash
docker compose up -d
```

This starts:
- **Nginx Proxy Manager** — reverse proxy + its own web UI (port 81) for
  managing proxy hosts and SSL certs without hand-editing nginx config.
- **frontend** — the branded landing page listing available tools.

First-time NPM login: `http://<lxc-ip>:81`, default `admin@example.com` /
`changeme` — change both immediately.

In the NPM UI, add a Proxy Host pointing your lab domain/subdomain at the
`frontend` container (`frontend:80` on the shared `proxy` network). Add
another Proxy Host per app as each one comes online.

## 5. Adding a new web app later

1. `git clone` the app's repo onto the LXC (sibling directory to this one, or
   wherever you keep app repos).
2. Add a service block to `docker-compose.yml` here (or give the app its own
   compose file and just make sure it joins the `proxy` external network).
3. `docker compose up -d` to start/refresh.
4. Add a Proxy Host in NPM pointing at the new container.
5. Flip the placeholder card on the landing page to a live link.
