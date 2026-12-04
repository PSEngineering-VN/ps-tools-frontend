# Lab Web App Server — Setup

Target: dedicated Proxmox LXC. Goal: Docker running a landing page and, over
time, each web app as its own compose service, each published on its own
port. An existing nginx instance on another LXC reverse-proxies to these
ports — no reverse proxy runs on this LXC.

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

The apparmor line is required in practice: Docker's default runtime tries to
set `net.ipv4.ip_unprivileged_port_start` per-container at startup, and
AppArmor blocks that write even with nesting+keyctl alone. Symptom if it's
missing: `docker run hello-world` fails with
`open sysctl net.ipv4.ip_unprivileged_port_start file: ... permission denied`.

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
- **frontend** — the branded landing page listing available tools, published
  on `http://<lxc-ip>:8080`.

On your existing nginx LXC, add a reverse-proxy entry for your lab
domain/subdomain pointing at `http://<this-lxc-ip>:8080`. Add another entry
per app as each one comes online, on its own port.

## 5. Adding a new web app later

1. `git clone` the app's repo onto the LXC (sibling directory to this one, or
   wherever you keep app repos).
2. Add a service block to `docker-compose.yml` here (or give the app its own
   compose file) with a unique published port, e.g. `8081:80`.
3. `docker compose up -d` to start/refresh.
4. Add a reverse-proxy entry on the existing nginx LXC pointing at the new
   port.
5. Flip the placeholder card on the landing page to a live link.
