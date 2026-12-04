# Handover — ps-tools-frontend

## What this is

A lab web app server: one Docker-hosted landing page listing internal tools,
with each tool as its own compose service down the line. Repo:
`https://github.com/PSEngineering-VN/ps-tools-frontend` (private, GitHub org
`PSEngineering-VN`).

Live right now: a branded landing page running on a dedicated Proxmox LXC,
reachable at `http://pstools.arctiq.lab` via an existing nginx instance on a
*separate* LXC. FW Convertor is still a placeholder ("Coming soon"). CUBE
Dial Plan Troubleshooter has a real app — repo
`https://github.com/PSEngineering-VN/cube-dial-plan-troubleshooter` — wired
into this stack's `docker-compose.yml` on port `8081`, pending the LXC-side
clone/deploy and an nginx proxy host entry for `cube.arctiq.lab`.

## Infrastructure as built

- **Proxmox LXC**: CTID `109`, hostname `ps-tools`, Debian 12, unprivileged,
  static IP `10.254.90.13/24`, gateway `10.254.90.1`.
- **Docker**: installed inside that LXC (docker-ce + compose plugin).
- **Reverse proxy**: NOT on this LXC. An nginx instance on a different,
  pre-existing LXC proxies `pstools.arctiq.lab` → `10.254.90.13:8080`.
- **Compose stack** (`/opt/ps-tools-frontend` on the LXC): just one service,
  `frontend`, built from `./frontend`, published on host port `8080`.

## What got done this session

1. Scaffolded the repo: `docker-compose.yml`, `frontend/` (Dockerfile +
   `index.html` + `css/style.css`), `SETUP.md` (Docker-on-LXC instructions).
2. Created GitHub repo under the `PSEngineering-VN` org account (not Joey's
   personal `joeyrivas` account) and pushed.
3. Walked through creating LXC 109 from scratch in Proxmox, installing
   Docker, and fixing issues as they came up (see Gotchas).
4. Originally stood up Nginx Proxy Manager (NPM) as the reverse proxy inside
   this stack — turned out redundant, since there's already a dedicated
   nginx LXC for this. Removed NPM entirely: deleted the container/volumes,
   dropped it from `docker-compose.yml`, and switched `frontend` to publish
   directly on `8080:80` so the existing nginx can proxy to it.
5. Set up the `pstools.arctiq.lab` proxy host entry on the existing nginx,
   pointing at `10.254.90.13:8080`. Confirmed working.
6. Deleted `LXC-SETUP.md` from the repo (LXC-creation steps were one-time
   setup, not needed as living repo documentation).

## Gotchas / lessons learned

- **Proxmox GUI shell can silently hang.** Several commands appeared to
  "print nothing" (including `echo hello`) — the shell session itself had
  stalled, not a real command failure. Fix is to close and reopen the
  console. If literally everything returns blank, suspect the shell, not the
  system.
- **Paste markdown fences into a real shell and they break things.** A
  `pct create ...` command with backtick fences and line-continuation
  backslashes pasted into the Proxmox GUI shell did nothing useful. Always
  give/paste shell commands as a single line with no ``` fences.
- **Docker in an unprivileged LXC needs `lxc.apparmor.profile: unconfined`
  in practice**, not just `nesting=1,keyctl=1`. Without it,
  `docker run hello-world` fails with
  `open sysctl net.ipv4.ip_unprivileged_port_start file: ... permission denied`
  — Docker tries to set that sysctl per-container at startup and AppArmor
  blocks the write. Set via
  `echo "lxc.apparmor.profile: unconfined" >> /etc/pve/lxc/<CTID>.conf`
  on the Proxmox host, then `pct stop/start`.
- **Storage pool names aren't always `local-lvm`.** This host's
  container-capable pool is named `VM-Images`. Always check `pvesm status`
  before hardcoding a storage name in `pct create`.
- **Template filenames include a real version number**, not a placeholder —
  run `pveam update && pveam available | grep debian-12` (and
  `pveam download local <filename>` if not already present) to get the exact
  string for `pct create`.
- **`gh` active account drifts.** Pushing to the `PSEngineering-VN` org repo
  failed with a 403 against `joeyrivas` partway through the session even
  after an earlier successful push — `gh auth switch --hostname github.com
  --user PSEngineering-VN` plus `gh auth setup-git` (to refresh git's
  credential helper) fixed it. If a push 403s unexpectedly, check
  `gh auth status` for which account is active before assuming a permissions
  problem on GitHub's side.
- **Hand-editing files in nano over a pasted terminal can mangle lines** —
  the compose file briefly had `- :"8080:80"` instead of `- "8080:80"`,
  which broke `docker compose up` with `invalid containerPort: 80`. Worth a
  quick `cat` of any file after a nano edit session before relying on it.

## Stray local files (not committed, safe to remove)

`npm_data/` and `npm_letsencrypt/` exist as empty directories in the local
working copy (`/Users/joey.rivas@verinext.com/Development/projects/ps-tools-frontend`)
left over from the NPM experiment. They were never committed to git. Fine to
`rm -rf` them locally; they don't exist on the LXC anymore either.

## Next steps

1. Build the actual **FW Convertor** and **CUBE Dial Plan Troubleshooter**
   web apps, each in its own GitHub repo (also under `PSEngineering-VN`).
2. For each app: clone it onto the LXC (`/opt/<app-repo>` or similar), add a
   service block to `docker-compose.yml` in this repo with a unique
   published port (`8081:80`, `8082:80`, ...), `docker compose up -d`, then
   add a matching proxy host entry on the existing nginx LXC.
3. Flip the corresponding placeholder card in `frontend/index.html` from
   "Coming soon" to a live link once each app is reachable.
4. No real company branding/colors applied yet — `frontend/css/style.css`
   uses placeholder CSS variables (`--brand-primary`, `--brand-accent`) at
   the top of the file, swap those in when brand assets are available.
5. Git commits in this repo are currently authored as a generic
   `PSEngineering-VN <noreply@verinext.com>` placeholder identity — confirm
   if that should be a real name/email instead.

## Key files

- `docker-compose.yml` — the whole stack; one `frontend` service today, add
  siblings here for each new app.
- `frontend/index.html`, `frontend/css/style.css` — the landing page and its
  placeholder brand styling.
- `SETUP.md` — Docker-on-LXC install steps and how to bring the stack up;
  kept as living documentation (unlike the now-deleted `LXC-SETUP.md`, which
  covered one-time LXC creation and was removed from the repo).
