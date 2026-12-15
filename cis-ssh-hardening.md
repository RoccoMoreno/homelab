# CIS hardening: patching + SSH (Wazuh-guided)

**Date:** Dec 15, 2026
**Target:** DigitalOcean droplet, Ubuntu 24.04 (Wazuh agent 001)
**Benchmark:** CIS Ubuntu Linux 24.04 LTS Benchmark v1.0.0, via Wazuh Security Configuration Assessment (SCA)

## Starting point

After connecting the droplet to Wazuh ([previous write-up](wazuh-agent-over-tailscale.md)), the first scans showed:

- **CIS score: 51%** (123 passed / 114 failed / 42 not applicable)
- **9 failed SSH checks**
- **Vulnerability Detection:** 81 critical / 1,905 high, almost all from two kernel packages
- **MITRE ATT&CK:** Credential Access and Lateral Movement alerts from internet bots attempting SSH logins (blocked by key-only auth + fail2ban)

## Part 1: Kernel patching

The vulnerability count came almost entirely from `linux-image-6.8.0-146` and `linux-image-6.8.0-155`.

```bash
uname -r                       # 6.8.0-146-generic -> running the OLD kernel
ls /var/run/reboot-required    # file existed -> a reboot was pending
sudo apt update && sudo apt upgrade
sudo reboot
uname -r                       # 6.8.0-155-generic
sudo apt autoremove            # removed nothing
```

**Finding:** Ubuntu had automatically installed the new kernel but was still running the old one until a reboot.

**Decision:** I kept the previous kernel (146) installed. Ubuntu keeps it on purpose as a fallback in case the new kernel fails to boot. Its CVEs still show in the scanner, but they can't be exploited while it isn't running.

**Lesson:** a vulnerability count needs context. Ask: is the package running, is it reachable, and is there a fix?

## Part 2: SSH hardening (9 CIS checks)

### Approach

- All settings go in **one drop-in file**, `/etc/ssh/sshd_config.d/10-cis.conf`, instead of editing the main `sshd_config`. That keeps the CIS changes in one place and makes them easy to review or undo.
- Ubuntu's `sshd_config` has `Include /etc/ssh/sshd_config.d/*.conf` at the top, and **the first value sshd finds for a setting wins**. The `10-` prefix makes this file load first.
- The routine for every change:
  1. `sudo sshd -t` to test the syntax (this caught a broken file before it went live)
  2. `sudo systemctl restart ssh`
  3. Log in from a **new** terminal while keeping the old session open
  4. `sudo sshd -T | grep <setting>` to confirm the setting SSH is actually using

### Final config

```
MaxAuthTries 4
LoginGraceTime 60
ClientAliveInterval 20
ClientAliveCountMax 20
MaxStartups 10:30:60
Banner /etc/issue.net
DisableForwarding yes
MACs -umac-64-etm@openssh.com,umac-64@openssh.com,umac-128-etm@openssh.com
AllowUsers <admin-user>
```
(Username redacted for this public repo.)

### What each setting does

| CIS check | Setting | Why |
|---|---|---|
| 35640 (5.1.1) | `chmod 600` on `sshd_config` and drop-ins (was 644) | Only root can read or change SSH settings |
| 35655 (5.1.16) | `MaxAuthTries 4` | Fewer login attempts per connection slows brute force |
| 35652 (5.1.13) | `LoginGraceTime 60` | Drops connections that haven't authenticated within 60 seconds |
| 35646 (5.1.7) | `ClientAliveInterval 20`, `ClientAliveCountMax 20` | Drops dead connections; doesn't kick idle users |
| 35657 (5.1.18) | `MaxStartups 10:30:60` | After 10 pending logins, starts refusing 30% of new ones, rising to 100% at 60; limits connection floods |
| 35644 (5.1.5) | `Banner /etc/issue.net` | Shows a warning before login. Also replaced the default banner, which revealed the exact OS version (information disclosure) |
| 35647 (5.1.8) | `DisableForwarding yes` | Disables port, agent and X11 forwarding, so an intruder can't tunnel traffic or move data out through SSH. Trade-off: VS Code Remote-SSH needs forwarding |
| 35654 (5.1.15) | `MACs -...` | Removes the weak 64-bit-tag MACs that were enabled. Kept the SHA-2 `etm` MACs because Ubuntu 24.04's OpenSSH 9.6 already fixes CVE-2023-48795 (Terrapin) |
| 35643 (5.1.4) | `AllowUsers` | Only one named account can SSH in, even if other accounts exist |

### Safety

- Every change was tested with a second login before closing the working session.
- Backup way in if SSH breaks: DigitalOcean **Recovery Console**, which doesn't use SSH.

## Result

- **SSH checks: 9 failed -> 0 failed** (`result=failed and title~ssh` returns 0)
- The CIS score summary updates after the agent's next full scan (12-hour cycle)

## Lessons

- `sshd -t` before every restart. It caught a malformed config that would have broken SSH.
- `ssh_config` (client) and `sshd_config` (server, the "d" is for daemon) are different files.
- In SSH config lists, no spaces after commas. A space ends the value.
- Wazuh reports SCA changes per check right away, but the summary score waits for a full scan.

## Next

- [ ] Work through non-SSH CIS failures (auditd, filesystem, password policy)
- [ ] Turn on real-time File Integrity Monitoring for `/etc/ssh`
- [ ] Re-check Vulnerability Detection after the next scan
