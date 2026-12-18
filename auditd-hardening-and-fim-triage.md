# auditd hardening + a FIM alert triage (Wazuh-guided)

**Date:** Dec 18, 2026
**Target:** DigitalOcean droplet, Ubuntu 24.04 (Wazuh agent 001)
**Benchmark:** CIS Ubuntu Linux 24.04 LTS Benchmark v1.0.0, via Wazuh SCA
**Previous:** [Wazuh agent over Tailscale](wazuh-agent-over-tailscale.md) → [CIS SSH hardening](cis-ssh-hardening.md)

## Score progress

| Date | Passed | Failed | N/A | Score |
|---|---|---|---|---|
| Dec 14 (first scan) | 123 | 114 | 42 | 51% |
| Dec 18 (after SSH hardening) | 133 | 104 | 42 | 56% |
| Dec 18 (after auditd + rules) | 157 | 105 | 17 | 59% |
| Dec 18 (after immutable lock) | 158 | 104 | 17 | **60%** |

Installing auditd made 25 "not applicable" checks applicable, which is why both N/A and Failed moved. Most of those 25 now pass. The rest are documented below as accepted risks or a false positive.

## Part 1: Alert triage, FIM change to password binaries

**Alert:** FIM, integrity checksum changed (rule 550, level 7) on `/usr/sbin/chpasswd`, `pwconv`, `pwunconv`, `shadowconfig`, `cpgr`.

**Why it mattered:** attackers sometimes replace system password tools with backdoored versions (rootkits).

**Investigation:**
```bash
dpkg -S /usr/sbin/chpasswd                     # -> package: passwd
grep -A4 passwd /var/log/apt/history.log       # -> passwd + login upgraded 4ubuntu3.2 -> 3.4
                                               #    on 2026-12-17 06:04 by unattended-upgrade
sudo dpkg -V passwd                            # -> no output: every file matches vendor checksums
```

**Verdict:** Benign, an authorized automatic security update.

**Finding:** the change happened Dec 17 06:04, but Wazuh reported it Dec 18 10:39, about 28 hours later, because FIM scans on a schedule. Recommendation: real-time FIM for `/etc/ssh` and `/usr/sbin`.

## Part 2: Installing auditd

auditd is the Linux kernel's audit system. FIM checks files on a schedule, but auditd records events as they happen and keeps the real user behind them (`auid`), even after `sudo`.

```bash
sudo apt install auditd audispd-plugins
sudo systemctl enable auditd
sudo systemctl start auditd
```

Within minutes it recorded live SSH brute-force attempts:
```
acct=(invalid user) addr=2.57.121.112 res=failed      # bot
acct=(invalid user) addr=138.226.239.234 res=failed   # bot
id=rocco ... terminal=/dev/pts/1 res=success          # me
```
Tip: `ausearch -i` turns hex usernames and numeric IDs into readable text.

## Part 3: Auditing from boot (GRUB)

Processes that start before auditd aren't audited unless the kernel itself is told to audit. In `/etc/default/grub`:
```
GRUB_CMDLINE_LINUX="audit=1 audit_backlog_limit=8192"
```
Then `sudo update-grub`, reboot, and confirm with `cat /proc/cmdline`.

- I used `GRUB_CMDLINE_LINUX` (not `_DEFAULT`) so the settings apply to recovery-mode boots too.
- I left DigitalOcean's `_DEFAULT` console settings alone, because the Recovery Console depends on them.
- `audit_backlog_limit=8192` is the in-memory event buffer. `auditctl -s` shows `lost 0`, so no events have been dropped.

## Part 4: Audit rules (51 rules, 17 CIS checks)

All rules are in `/etc/audit/rules.d/50-cis.rules` ([full file](50-cis.rules)), loaded with `augenrules --load`, and checked with `auditctl -l | wc -l` → 51.

| Key | What it records |
|---|---|
| `scope` | Changes to sudoers (who gets admin) |
| `sudo_log_file` | Writes to `/var/log/sudo.log` |
| `time-change` | Clock and time zone changes (attackers use these to scramble timelines) |
| `system-locale` | Hostname, `/etc/hosts`, network config, login banners |
| `access` | Failed file access by real users (`EACCES` / `EPERM`) |
| `identity` | Changes to users, groups, passwords and PAM |
| `perm_mod` | chmod / chown / extended attribute changes by users |
| `mounts` | Filesystem mounts by users |
| `session`, `logins` | utmp / wtmp / btmp / lastlog (attackers wipe these) |
| `delete` | File deletes and renames by users |
| `MAC-policy` | AppArmor policy changes |
| `perm_chng`, `usermod`, `kernel_modules` | Use of chcon / setfacl / chacl, usermod, and kernel module load/unload |

Notes:
- `${UID_MIN}` in the CIS remediations is `1000` on Ubuntu, the first regular user.
- `-F path=` rules fail to load if the program doesn't exist. `setfacl` and `chacl` needed the `acl` package first.
- The dashboard's remediation text put every rule on one line and added stray spaces (`exit=- EACCES`). Each rule has to be on its own line.

Result: `result=failed and title~collected` → **0**.

### A real sudo log
`/var/log/sudo.log` didn't exist (Ubuntu logs sudo to the journal by default). Added it safely with visudo, which checks syntax before saving:
```bash
sudo visudo -f /etc/sudoers.d/01-sudo-log
# Defaults logfile="/var/log/sudo.log"
```
Now every sudo command is written to that file, and auditd records any change to it (`key=sudo_log_file`).

### Locking the config (immutable)
`/etc/audit/rules.d/99-finalize.rules`:
```
-e 2
```
`auditctl -s` → `enabled 2`. Proof:
```
$ sudo auditctl -D
Error deleting rule (Operation not permitted)
```
Not even root can change or disable auditing without a reboot, and the failed attempt itself is logged.

## Accepted risks

| CIS check | Requirement | Reason |
|---|---|---|
| 35532–35535 | Separate `/var/log/audit` partition | Repartitioning a live 1 GB single-disk droplet isn't practical. Events are also forwarded to Wazuh. |
| 35728 | Never delete audit logs | Keeping them forever would fill the small disk. Rotation stays on, and Wazuh keeps the long-term copy. |
| 35729 | Halt or single-user mode when the audit disk is full | On one small server, going down causes more harm than it prevents. |
| 35730 | `space_left_action` email/exec/single/halt | No warn-only value passes. Email would need a mail server, and single/halt take the server offline. |
| Kernel 6.8.0-146 CVEs | Old kernel still installed | Kept as a fallback boot option. It isn't running (`uname -r` = 155). |

CIS is written for regulated environments where an unaudited system is worse than a system that's down. For a single homelab server, availability matters more, and Wazuh keeps an off-host copy of the events.

## False positive

**35755, audit tools mode:** `stat -c "%n %a"` shows all six audit tools at **755**, which CIS allows and which is in the check's own allowed list. The check still fails, so the policy logic looks inverted. The system already complies.

## Lessons

- A scanner result is a claim to verify, not a fact (35755).
- A vulnerability count needs context: is it running, is it reachable, is there a fix?
- Never edit sudoers with plain nano. Use `visudo`.
- Lock the audit config last, because after `-e 2` every rule change needs a reboot.
- Some CIS controls trade availability for auditability. Deciding and documenting that trade-off is part of the job.

## Next

- [ ] Real-time FIM for `/etc/ssh` and `/usr/sbin`
- [ ] fail2ban: longer bans plus the `recidive` jail (14 bans so far, but they expire after 10 minutes)
- [ ] Next CIS area: kernel modules, password policy, ufw
