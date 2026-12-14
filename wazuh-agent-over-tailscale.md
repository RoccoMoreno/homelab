# Wazuh agent over Tailscale (+ PC rebuild)

**Date:** Dec 13–14, 2026

## Goal

Monitor my DigitalOcean droplet (Ubuntu 24.04) with the Wazuh SIEM running on my home PC, without opening any ports on my home router.

## Setup

| Piece | Where it runs |
|---|---|
| Wazuh manager, indexer, dashboard (v4.14.11, single-node Docker) | Windows 11 PC, Docker Desktop + WSL 2 |
| Wazuh agent (v4.14.11) | DigitalOcean droplet, Ubuntu 24.04 |
| Tailscale | Both machines |

```
Droplet (agent) --Tailscale (WireGuard)--> Windows PC :1514/:1515 --> Docker --> Wazuh manager
```

## Part 1: PC rebuild (HDD to NVMe SSD)

The PC was running Windows on a 1 TB HDD and was very slow.

1. Backed up my WSL Ubuntu: `wsl --export Ubuntu C:\wsl-backup\ubuntu.tar`
2. Made a Windows 11 USB installer. The Media Creation Tool got stuck at 0%, so I used the official ISO and Rufus instead.
3. Installed the NVMe SSD in the M.2 slot and unplugged the HDD so the bootloader would go on the SSD.
4. Did a clean install of Windows 11 on the SSD, then reconnected the HDD as D: for storage.
5. Restored WSL: `wsl --import Ubuntu C:\WSL\Ubuntu D:\wsl-backup\ubuntu.tar`
6. Reinstalled Docker Desktop (WSL 2 backend) and redeployed Wazuh.

### Problems I hit

- **Docker Desktop and the WSL export conflicted.** Docker tried to connect to Ubuntu while the export had it locked. Fix: quit Docker Desktop during the export.
- **`HCS_E_SERVICE_NOT_AVAILABLE` on `wsl --import`.** The Virtual Machine Platform feature wasn't really active: the `vmcompute` and `hns` services didn't exist. Fix: re-enabled Virtual Machine Platform and Windows Subsystem for Linux in `optionalfeatures`, then restarted.
- **OneDrive "red X" on copied files.** Signing in with a Microsoft account turned on OneDrive folder backup, and large videos went over the free storage. Fix: turned off folder backup so files stay local.

## Part 2: Changing the default Wazuh admin password

Followed Wazuh's Docker procedure:

1. Updated `INDEXER_PASSWORD` in `docker-compose.yml`. A `$` in the password must be written as `$$` there.
2. Generated a bcrypt hash with the indexer's `hash.sh` tool.
3. Put the hash in `config/wazuh_indexer/internal_users.yml`. YAML indentation matters here.
4. Restarted the stack and applied the change with `securityadmin.sh` inside the indexer container.

## Part 3: Connecting the droplet as an agent

### Why Tailscale and not port forwarding

The agent needs to reach the manager on TCP **1514** (events) and **1515** (enrollment). Port forwarding would expose my home IP and those ports to the whole internet. Tailscale puts both machines on a private WireGuard network instead, so nothing is exposed publicly.

### Steps

1. Installed Tailscale on Windows (`winget`) and on the droplet (official install script), and brought both up with `tailscale up`.
2. Added a Windows Firewall rule that allows only Tailscale's address range:
   ```powershell
   New-NetFirewallRule -DisplayName "Wazuh agents via Tailscale" -Direction In -Protocol TCP -LocalPort 1514,1515 -RemoteAddress 100.64.0.0/10 -Action Allow
   ```
3. Tested from the droplet: `nc -zv <PC tailscale IP> 1515` succeeded.
4. Added Wazuh's GPG key and apt repo, then installed the agent **pinned to the manager's version** (an agent can't be newer than its manager):
   ```bash
   sudo WAZUH_MANAGER="<PC tailscale IP>" apt-get install wazuh-agent=4.14.11-1
   sudo systemctl daemon-reload
   sudo systemctl enable wazuh-agent
   sudo systemctl start wazuh-agent
   ```
5. Commented out the Wazuh repo line so `apt upgrade` can't push the agent past the manager's version.

### Lessons

- `sudo` on the first half of a pipe doesn't carry over. With `echo ... | sudo tee /etc/...`, the `sudo` has to be on `tee`, the command that writes the file.
- Every command joined by `&&` needs its own `sudo`.
- Use `nc -zv` to test a port, not `ping`. Windows blocks ping by default.

## Result

- Agent **001** is **Active** in the dashboard, connecting over Tailscale.
- First CIS Ubuntu 24.04 Benchmark score (Security Configuration Assessment): **51%** (123 passed / 114 failed).
- MITRE ATT&CK tactics are showing up from my own admin activity (sudo, SSH logins).

## Next

- [ ] Work through the failed CIS checks and raise the score
- [ ] Test File Integrity Monitoring (create/delete a file in `/etc`)
- [ ] Review SSH brute-force alerts alongside fail2ban
- [ ] Add the Windows PC and the Mac as agents
