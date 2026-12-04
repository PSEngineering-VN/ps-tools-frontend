# New LXC — Quick Setup

Creating a dedicated container for this stack (separate from the project
tracker LXC).

## 1. Create the container (Proxmox UI or CLI)

CLI, from the Proxmox host shell. Paste as one line (the GUI shell can mishandle
pasted line-continuations/backslashes):

```
pct create 109 local:vztmpl/debian-12-standard_12.12-1_amd64.tar.zst --hostname ps-tools --cores 2 --memory 2048 --swap 512 --rootfs VM-Images:16 --net0 name=eth0,bridge=vmbr0,ip=dhcp --unprivileged 1 --features nesting=1,keyctl=1 --onboot 1
```

Adjust: CTID (`109`), template filename (confirm with `pveam list local | grep debian`
— version numbers change over time; run `pveam update` then `pveam available | grep debian-12`
and `pveam download local <filename>` first if it's not already downloaded), storage
pool for `--rootfs` (check `pvesm status` first — this host's container-capable pool
is `VM-Images`, not the default `local-lvm`), bridge (`vmbr0`), and resources to
match your host's capacity (`nproc` / `free -h` / `df -h` to check headroom first).

Static IP instead of DHCP: `--net0 name=eth0,bridge=vmbr0,ip=192.168.x.x/24,gw=192.168.x.1`

This stack uses `10.254.90.13/24`, gateway `10.254.90.1`. If the container was
already created with DHCP, convert it afterward from the Proxmox host (no
need to recreate):

```bash
pct set 109 --net0 name=eth0,bridge=vmbr0,ip=10.254.90.13/24,gw=10.254.90.1
pct reboot 109
```

## 2. Start it

```bash
pct start 102
```

## 3. Confirm nesting/keyctl landed

```bash
pct config 102 | grep features
```

Should show `features: nesting=1,keyctl=1`. If you created via the GUI
instead, set this under the container's **Options → Features** before
starting.

## 4. Enter the container and do baseline setup

```bash
pct enter 102
```

```bash
apt update && apt upgrade -y
apt install -y curl git sudo vim
```

(Optional) create a non-root user instead of working as root:

```bash
adduser deploy
usermod -aG sudo deploy
```

## 5. Hand off to Docker install

Once the container is up and reachable, continue with `SETUP.md` in this
repo — Docker install, cloning `ps-tools-frontend`, and `docker compose up -d`.
