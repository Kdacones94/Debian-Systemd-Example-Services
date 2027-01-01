# Debian-Systemd-Example-Services

## Project Summary

Superproject repository (`https://github.com/Kdacones94/Debian-Systemd-Example-Services.git`) maintained by `Kdacones94` for Debian 13 (Trixie) `systemd` automation services packaged as individual Git submodules under `submodules/`.

## 1. Identifier Syntax

All scripts, unit files, and syslog identifiers must follow this hierarchical structure:

**Format:** `[ACTION]-[SUBSYSTEM][TASK].[VARIANT]-[kebab-case-slug].[ext]`  
**Example:** `MNT-0302.001-prune-zfs-snapshots.sh`
*   **`[ACTION]` (3 uppercase letters):** The operational lifecycle phase or side-effect profile of the task.
*   **`[SUBSYSTEM]` (2 digits):** The core OS subsystem targeted (`01`–`09`).
*   **`[TASK]` (2 digits):** The specific administrative operation (`01`–`99`).
*   **`[VARIANT]` (3 digits):** Implementation variation or OS family (`000` for universal/distro-agnostic, `001+` for specific distros/tools).

---

## 2. Action Prefixes (`[ACTION]`)

Prefixes indicate execution safety and intent:

| Prefix | Category | Operational Intent & Side Effects |
| :--- | :--- | :--- |
| **`PRV`** | **Provision** | Initial setup, bootstrapping, package installation, creating new resources. |
| **`CFG`** | **Configure** | Applying desired state, modifying configuration files, tuning parameters. |
| **`AUD`** | **Audit** | **Read-only** checks, health monitoring, drift detection, compliance scans. |
| **`MNT`** | **Maintenance** | Routine upkeep, log rotation, cache pruning, certificate renewals, patching. |
| **`BKP`** | **Backup/Restore** | Snapshots, database dumps, offsite syncs, disaster recovery verification. |
| **`INC`** | **Incident** | Emergency break-glass remediation, host isolation, killing runaway processes. |

---

## 3. OS Subsystem Codes (`[SUBSYSTEM]`)

Two-digit blocks map tasks to specific operating system layers:

| Code | OS Subsystem | Scope & Typical Tasks |
| :--- | :--- | :--- |
| **`01`** | **Kernel & Hardware** | `sysctl` tuning, kernel modules, CPU/memory/SMART hardware diagnostics |
| **`02`** | **Boot & Init (`systemd`)** | GRUB updates, `systemd` unit control, failed service recovery |
| **`03`** | **Storage & Filesystems** | LVM resizing, `/etc/fstab` validation, ZFS/Btrfs scrubs, inode cleanup |
| **`04`** | **Users, Groups & Auth** | `sudoers` rules, PAM configuration, SSH key rotation, UID/GID audits |
| **`05`** | **Networking & DNS** | Interface bonding, static routes, `/etc/resolv.conf`, MTU/latency checks |
| **`06`** | **Firewall & Packet Filter** | `nftables`/`iptables` rulesets, fail2ban jails, open port audits |
| **`07`** | **Packages & Patching** | Unattended upgrades, repository pinning, orphaned package removal |
| **`08`** | **Logs & Telemetry** | `journald` vacuuming, `rsyslog` forwarding, metric exporter checks |
| **`09`** | **Containers & Virtualization** | Docker/Podman cleanup, KVM/QEMU snapshots, cgroup limits |

---

## 4. Standard Conventions & Rules

### Pairing Configuration and Audit IDs

*   A state-changing script (`CFG`) and its corresponding verification check (`AUD`) must share the exact same numeric `[SUBSYSTEM][TASK].[VARIANT]` identifier.
*   *Example:* `CFG-0101.001-apply-sysctl.sh` sets kernel parameters; `AUD-0101.001-verify-sysctl.sh` checks for drift against those parameters.

### Variant Numbering (`.000` vs `.001+`)

*   **`.000`**: Distro-agnostic POSIX/Bash scripts that run across any Linux distribution.
*   **`.001+`**: OS- or tool-specific implementations (e.g., `.001` for Debian/Ubuntu `apt`, `.002` for RHEL/Rocky `dnf`).

### Number Range Reservations

*   **`01`–`49` (Task digits):** Core OS baseline and standard infrastructure tasks.
*   **`50`–`99` (Task digits):** Custom organization-, environment-, or application-specific tasks.
*   **Deprecation:** Never reuse retired IDs. Mark deprecated scripts as `DEPRECATED` in metadata headers and indexes.

### Exit Codes & Logging Standards

*   **Audit Scripts (`AUD-*`):** Must follow standard monitoring exit codes (`0` = OK, `1` = Warning, `2` = Critical, `3` = Unknown).
*   **Syslog Tagging:** All scripts must log to syslog/`journald` using their exact taxonomy ID as the tag (e.g., `logger -t "MNT-0801.001"` or `SyslogIdentifier=MNT-0801.001` in `systemd` units).

### Required Script Metadata Header

Every generated script must include a parseable metadata block at the top:

```bash
#!/usr/bin/env bash
# ID:          MNT-0801.001
# Name:        vacuum-journald
# Action:      Maintenance
# Subsystem:   Logs & Telemetry
# Description: Caps systemd journal disk usage to 500MB and 14 days retention.
# Safe-DryRun: Yes (--dry-run supported)
```
—-

This is the sample body of  a script file following the metadata: 

Readonly Variables
Global Variables

Import ("source scriptname") of external source code

Functions
 `-. function local variables
 `-. clearly describe interfaces: return either a code or string

Main
 `-. option parsing
 `-. log file and syslog handling
 `-. temp. file and named pipe handling
 `-. signal trap

 --------------------------------------------------------------------------
 To keep in mind:
 - quoting of all variables passed when executing sub-shells or cli tools
 - testing of functions, conditionals and flow (see style guide)
 - makes restricted mode ("set -r") for security sense here?


----
----

# Submodules

| Script ID | Submodule Path | Category | Packages |
| :--- | :--- | :--- | :--- |
| `CFG-0101.001` | `submodules/CFG-0101.001-sysctl-hardening` | Kernel & Hardware | `procps, sed, coreutils, systemd` |
| `CFG-0201.001` | `submodules/CFG-0201.001-apparmor-hardening` | Boot & Init (systemd) | `apparmor, apparmor-utils, auditd, systemd, coreutils, grep` |
| `AUD-0202.001` | `submodules/AUD-0202.001-systemd-unit-audit` | Boot & Init (systemd) | `systemd, coreutils` |
| `AUD-0301.001` | `submodules/AUD-0301.001-lvm-capacity` | Storage & Filesystems | `lvm2, gawk, coreutils, systemd` |
| `MNT-0302.001` | `submodules/MNT-0302.001-tmpfiles-cleanup` | Storage & Filesystems | `systemd, coreutils, gawk` |
| `CFG-0401.001` | `submodules/CFG-0401.001-sudoers-policy` | Users, Groups & Auth | `sudo, coreutils, systemd` |
| `CFG-0402.001` | `submodules/CFG-0402.001-polkit-rules` | Users, Groups & Auth | `polkitd, gawk, coreutils, grep, systemd` |
| `CFG-0501.001` | `submodules/CFG-0501.001-wireguard-audit` | Networking & DNS | `wireguard-tools, iproute2, coreutils, systemd` |
| `CFG-0502.001` | `submodules/CFG-0502.001-chrony-ntp-hardening` | Networking & DNS | `chrony, apt, coreutils, systemd` |
| `CFG-0601.001` | `submodules/CFG-0601.001-nftables-baseline` | Firewall & Packet Filter | `nftables, systemd, coreutils, grep` |
| `CFG-0701.001` | `submodules/CFG-0701.001-unattended-upgrades` | Packages & Patching | `unattended-upgrades, apt-listchanges, apt, coreutils, systemd` |
| `MNT-0801.001` | `submodules/MNT-0801.001-journald-retention-watchdog` | Logs & Telemetry | `systemd, coreutils` |
| `CFG-0802.001` | `submodules/CFG-0802.001-auditd-baseline` | Logs & Telemetry | `auditd, audispd-plugins, coreutils, gawk, systemd` |

## Git Hooks & Templates
- Post-commit hook: `.git/hooks/post-commit` (invokes `.git/hooks/re-index.sh` after every commit).
- Re-index script: `.git/hooks/re-index.sh` (updates `INDEX.md`, `dependencies.md`, and `MANIFEST.sha256`).
- Issue & PR templates: `.git/ISSUE_TEMPLATE.md` and `.git/PULL_REQUEST_TEMPLATE.md` (mirrored in `.github/`).
